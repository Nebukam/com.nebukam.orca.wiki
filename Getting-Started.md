> [!NOTE]
> This page is about version 2. For version 1, see [what it was saying back then](https://github.com/Nebukam/com.nebukam.orca/wiki/Getting-Started/fa7e8fc0d91135ea09ad6b0e9a6b0e76559bff6b) and the [archive/v1](https://github.com/Nebukam/com.nebukam.orca/tree/archive/v1) branch.

# Introduction

The ORCA Simulation is computed in *steps*. A single step represents the time elapsed between the current state of the simulation and the next one. It's very much like your regular 'frame', but tied to a scalar value. *That just means you'll probably want to use `Time.deltaTime` as step value.*

There is a single object to deal with: `ORCASimulation`. It holds a few things (*any of which can be empty*), namely :
- [Agents](Agent) (*moved by each step*)
- [Obstacles](Obstacle) (*static, or dynamic for the ones that change often*)

...and you can ask it for [raycasts](Raycast) whenever you need some.

When the simulation runs a single step, it accounts for a variety of things, but the most important ones are the radius, the preferred velocity and the position of each [agent](Agent).  
*Agent collision is expressed as a circle, while obstacles are either open or closed polylines.*

> [!NOTE]
> Each simulation step is executed **in a vacuum**: it looks at where agents are, how fast they're going and where they would like to go, and that's it. *It does not rely on previous steps to yield accurate results*, so you can change any of that in between.

# Simulation setup

## Create the simulation

We only need to do this once, so we'll use `OnEnable`.

```CSharp
using UnityEngine;
using Unity.Mathematics; // ORCA uses the Unity.Mathematics package
using Nebukam.ORCA; // Import the ORCA package

public class MyORCASimulation : MonoBehaviour
{

    ORCASimulation m_simulation;

    void OnEnable()
    {
        // Set the plane on which agents move: XZ for a 3D project, XY for a 2D one.
        // Make sure to be coherent when setting agents initial position ;)
        m_simulation = new ORCASimulation(AxisPair.XZ);
    }

    void OnDisable()
    {
        // The simulation lives in native memory, nobody is going to clean that up for you
        m_simulation.Dispose();
    }

}
```

> [!WARNING]
> Don't forget `Dispose`, or Unity will complain about leaks. `OnEnable` and `OnDisable` are a good place for these two, as they are also called when scripts are reloaded while playing.

## Add agents to the simulation

Now let's add an agent to the simulation.  
You can do so where you see fit, just make sure you keep the `AgentId` you get somewhere: that's how you'll tell which agent you're talking about. For the sake of the example, we'll add this to our `OnEnable` method :

```CSharp
// Give our agent a radius
AgentSettings settings = AgentSettings.Default;
settings.radius = 0.5f;

// Set our agent max speed
// This allows the simulation to know to which extent (if any) it can overshoot the agent's velocity
// to accommodate avoidance.
settings.maxSpeed = 3f; // 3f = max 3 units per second.

// Create an agent inside the simulation.
// m_agent is an AgentId, a field of our class right next to m_simulation.
m_agent = m_simulation.AddAgent(new float3(0f, 0f, 0f), settings);

// Give our agent a preferred velocity
// This is the velocity the simulation will use as an 'intention'.
m_simulation.SetPrefVelocity(m_agent, new float3(2f, 0f, 0f));
```

We now have the most basic agent.

> There are a few more settings, and the default values aren't necessarily the ones you need. [Here is what they do](Agent#settings), and what to start with.

## Run the simulation

Finally, we want to update our simulation!  
There are three ways to do so, depending on who waits for what. Each of them has its own pros & cons.

![Timelines of the three ways of running a step. With Run, the main thread waits for the step. With Schedule and Complete, the step runs during the rest of the frame. With Schedule and TryComplete, the step can last longer than a frame.](images/steps.svg)

### `Run`
This is the most straightforward approach: once the method returns, the step is over.  
**Pro** : allows you to get the simulation results right away.  
**Con** : the main thread has nothing better to do than waiting. The step itself still runs on multiple threads.

```CSharp
void Update()
{

    // Do a whole step, using Time.deltaTime as a timestep
    m_simulation.Run(Time.deltaTime);

    // That's it, sim is up to date from there \o/
    // Use results...

}
```

### `Schedule`, then `Complete`
This is the one you want most of the time. Start a step, let it run in the background while Unity takes care of the rest of the frame, and get the results at the beginning of the next one.  
**Pro** : runs on multiple threads without clogging the main one. By the time you need the results, the step has most likely been over for a while.  
**Con** : the results of the simulation are offset by an `Update`.

```CSharp
void Update()
{

    // Wait for the step started during the previous frame, if it isn't over already.
    // The first time there is nothing to wait for, and that's fine.
    m_simulation.Complete();

    // That's it, sim is up to date from there
    // Use results, update preferred velocities, add agents...

    // Start the next step, in the background
    m_simulation.Schedule(Time.deltaTime);

}
```

> [!WARNING]
> **Do everything between `Complete` and `Schedule`.** Anything that has to do with agents or obstacles, such as `GetPosition` or `AddAgent`, still works once a step is started... but waits for it to be over first. You'd be back to `Run`, only less obvious.

### `Schedule`, then `TryComplete`
This one never waits, even when a step lasts longer than a frame. That's for huge crowds, or for when the rest of your game keeps all the threads busy.  
**Pro** : no matter how long a step takes, your framerate doesn't suffer from it.  
**Con** : there are new results only once in a while.

```CSharp
void Update()
{

    // Check if the step is over yet, and wraps it up if it is
    if (m_simulation.TryComplete())
    {

        // That's it, sim is up to date from there
        // Use results, update preferred velocities, add agents...

    }

    // Start the next step.
    // If the simulation is already running, the delta time will be added up
    // so the next step catches up with the current time.
    m_simulation.Schedule(Time.deltaTime);

}
```

A few things to know about that one:
- The first time, nothing has been scheduled yet and `TryComplete` returns `false`. Give agents their first preferred velocity when you create them.
- **Stay away from the simulation outside of the `if`.** `GetPosition` & co wait for the step to be over, and wrap it up themselves. There is nothing left to complete afterwards: `TryComplete` returns `false`, and your results are never used.
- Positions change every few frames only. Keep a copy of the latest ones, and have your characters go there smoothly, with `Vector3.MoveTowards` for instance.

> Not sure which one to use? Take the second one. A step is usually [a lot shorter than you'd think](https://github.com/Nebukam/com.nebukam.orca#performance): with 10,000 agents, it takes less than a millisecond.

## Reading back the simulation's result

So, that's all fun and games, we now have a running simulation with a single agent. But how do you get back the actual simulation result to make something out of it ?  
Remember our agent from earlier, `m_agent`? The simulation knows everything about it.

You can fetch the following from it :

```CSharp
// This is the agent's velocity within the simulation.
// That's the one that keeps it from hitting an obstacle or another agent.
float3 velocity = m_simulation.GetVelocity(m_agent);

// That's the agent's position, updated according to its computed velocity.
float3 position = m_simulation.GetPosition(m_agent);
```

If you do nothing from there, and keep the simulation running, agents keep going where they were going.  
You can edit their preferred velocity, settings and so on as you see fit, whenever you see fit, it will be accounted for by the next step.

> Something else moves your characters, such as a `CharacterController`? Give it the velocity of the agent, then tell the simulation where the character ended up with `SetPosition`.

## Result
Let's put everything together. One agent all by itself doesn't have much to avoid, so here are fifty of them.  
Drop this on an empty GameObject, press play, and move that GameObject around in the Scene view: everyone goes after it.

```CSharp
using UnityEngine;
using Unity.Mathematics; // ORCA uses the Unity.Mathematics package
using Nebukam.ORCA; // Import the ORCA package

public class MyORCASimulation : MonoBehaviour
{

    public int agentCount = 50;
    public float speed = 3f;

    ORCASimulation m_simulation;
    AgentId[] m_agents;
    Transform[] m_characters;

    void OnEnable()
    {

        m_simulation = new ORCASimulation(AxisPair.XZ);
        m_agents = new AgentId[agentCount];
        m_characters = new Transform[agentCount];

        AgentSettings settings = AgentSettings.Default;
        settings.radius = 0.5f;
        settings.height = 2f;
        settings.maxSpeed = speed * 1.5f;
        settings.timeHorizon = 2f;

        for (int i = 0; i < agentCount; i++)
        {

            // Somewhere around, on the ground
            Vector2 offset = UnityEngine.Random.insideUnitCircle * 15f;
            float3 start = transform.position + new Vector3(offset.x, 0f, offset.y);
            m_agents[i] = m_simulation.AddAgent(start, settings);

            // Something to look at. Replace it with your own characters!
            m_characters[i] = GameObject.CreatePrimitive(PrimitiveType.Capsule).transform;

        }

    }

    void Update()
    {

        m_simulation.Complete();

        for (int i = 0; i < m_agents.Length; i++)
        {

            // Simulation result.
            // Agents are on the ground, while the origin of a capsule is one unit above.
            float3 position = m_simulation.GetPosition(m_agents[i]);
            m_characters[i].position = position + math.up();

            // Go towards the GameObject, and slow down when getting close to it
            Vector3 toGoal = (float3)transform.position - position;
            m_simulation.SetPrefVelocity(m_agents[i], Vector3.ClampMagnitude(toGoal, speed));

        }

        m_simulation.Schedule(Time.deltaTime);

    }

    void OnDisable()
    {

        m_simulation.Dispose();

        foreach (Transform character in m_characters)
        {
            if (character != null) { Destroy(character.gameObject); }
        }

    }

}
```

# What's next?
- [What each agent setting does, and how to choose its value](Agent#settings)
- [Put some obstacles in their way](Obstacle)
- [Find out who can see who](Raycast)
- [Do all that from jobs](Using-Jobs), once there are too many agents for a `for` loop
