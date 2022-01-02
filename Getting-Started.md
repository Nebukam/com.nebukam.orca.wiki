# Introduction

The ORCA Simulation is computed in *steps*. A single step represent the time elasped between the current simulation step and the next result. It's very much like your regular 'frame', but tied to a scalar value. *That just means you'll probably want to use `Time.deltaTime` as step value.*

> :information_source: This page will go through creating what already exists within the (generic) ORCABundle.cs class, in order to make things more explicit. If you don't care, you can jump directly to [Using ORCABundle](Using-ORCABundle).

The ORCA Simulation needs a few things to run (*any of which can be empty*), namely :
- A list of [agents](Agent) (*simulated each step*)
- A list of [obstacles](Obstacle) (*static, computed once*)
- A list of dynamic [obstacles](Obstacle) (*moving/shape shifting, computed each step*)
- A list of [raycasts](Raycast) (*resolved each step*)
- A simulation solver

Each ingredient will be fed to the simulation, and it can run from there.
When the simulation run a single steps, it account for a variety of things, but the most important properties are each [agent](Agent)' `radius`, `prefVelocity` and `position`.  
*Agent collision is expressed as a circle, while obstacles are either open or closed polylines.*
> :warning: Each simulation step is executed **in a vaccum**, meaning that while the simulation takes care of maintaining Agents' position up to date, *a simulation step does not rely on previous steps to yield accurate results*.  


# Simulation setup

## Creating a basic wrapper

The basic requirements look like so :

```CSharp

using UnityEngine;
using Unity.Mathematics; // ORCA uses the unity.mathematic package
using Nebukam.ORCA; // Import the ORCA package

public class MyORCASimulation : MonoBehaviour{

    // Container for our agents
    protected AgentGroup<Agent> m_agents = new AgentGroup<Agent>();

    // Containers for our obstacles
    protected ObstacleGroup m_staticObstacles = new ObstacleGroup();
    protected ObstacleGroup m_dynamicObstacles = new ObstacleGroup();

    // Container for our raycasts
    protected RaycastGroup m_raycasts = new RaycastGroup();

    // The simulation solver
    protected ORCA m_orca;

}

```

## Instantiate & setup the simulation solver

Next, we'll instantiate & setup a new solved. We only need to do this once, so we'll use `Awake`.

```CSharp
void Awake(){

    // Create the solver
    m_orca = new Nebukam.ORCA.ORCA();

    // Set the plane on which we execute the simulation
    // Make sure to be coherent when setting agents initial position ;)
    m_orca.plane = AxisPair.XY; 

    // Set each of the simulation components
    // we initialized in properties earlier
    m_orca.agents = m_agents;
    m_orca.staticObstacles = m_staticObstacles;
    m_orca.dynamicObstacles = m_dynamicObstacles;
    m_orca.raycasts = m_raycasts;

}
```

Note that each container will be kept updated within the simulation as you update their content. For example, no need to do `m_orca.agent = m_agents` each time you made changes to the agents list.  *Additionally, if you are updating the simulation asynchronously, the changes will only be reflected on the next Schedule of the simulation, as data is 'locked' in place for the time of the simulation.*

## Add agents to the simulation

Now let's add an agent to the simulation.  
You can do so where you see fit, just make sure you keep a reference to it somewhere. For the sake of the example, we'll add this line to our `Awake` method :

```CSharp
// Create an agent inside the m_agents group directly.
Agent myFirstAgent = m_agents.Add(new float3(0f,0f,0f)) as Agent;

// Give our agent a radius
myFirstAgent.radius = 1f;
// Give our agent a prefered velocity
// This is the velocity the simulation will use as an 'intention'.
myFirstAgent.prefVelocity = new float3(1f,1f,0f);

// Set our agent maxSpeed
// This allows the simulation to know to which extent (if any) it can overshoot the agent's velocity
// to accomodate avoidance.
myFirstAgent.maxSpeed = 1f; //1f = max 1 unit per second.
```

We now have the most basic agent.

## Update the solver

Finally, we want to update our simulation!  
Since ORCA run on Unity's job system, you can execute the simulation synchronously, or asynchronously. Each method has its own pros & cons.

### Synchronous Update
This is the most straightforward approach, but also the most CPU-intensive approach.  
**Pro** : allows you to get the simulation results right away.  
**Con** : defeat the purpose of multi-threading (but still runs on multiple threads), can be super expensive depending on the complexity of the simulation.

```CSharp
// Synchronous method
```

### Asynchronous Update
This is less straightforward, but much more efficient.  
**Pro** : Runs asynchronously on multiple threads, unclog the mean thread.  
**Con** : The results of the simulation are offset by at least an `Update`, depending on the complexity of your setup.

```CSharp
// Asynchronous method
```

## Result
The final ORCABundle class :
> *Additional methods added to implement IDisposable*
