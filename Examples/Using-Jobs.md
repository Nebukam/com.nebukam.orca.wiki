> [!NOTE]
> This page is about version 2. Version 1 is on the [archive/v1](https://github.com/Nebukam/com.nebukam.orca/tree/archive/v1) branch.

Methods such as `GetPosition` and `SetPrefVelocity` deal with one agent at a time, on the main thread. With a few hundred agents that's perfectly fine, and you can stop reading here!

With thousands of them, that `for` loop ends up taking longer than the simulation itself. The way out is to do the same thing it does: work on all the agents at once, from jobs.

> New to jobs? Have a look at [Unity's job system](https://docs.unity3d.com/Manual/job-system.html) first.

## How it goes
The simulation gives you access to the arrays it works with:

| Array | What's in there |
| :--- | :--- |
| `positions` | Where agents are |
| `prefVelocities` | Where they would like to go, and how fast |
| `velocities` | Where they're actually going |
| `settings` | Their [AgentSettings](Agent#settings) |

In all of them, an agent is at its `AgentId.index`.

Since a step is made of jobs too, all you have to do is to chain yours with it:
1. A job of yours reads positions, and writes preferred velocities. Give its handle to `Schedule`, so the step waits for it.
2. The step runs.
3. Another job of yours reads the results. Make it depend on the handle that `Schedule` returned.

The main thread starts all that, and moves on to something else.

## Example
Same thing as in [Getting Started](Getting-Started#result), everyone goes after a target. Except that the main thread neither steers agents nor moves characters.

```CSharp
using UnityEngine;
using UnityEngine.Jobs;
using Unity.Burst;
using Unity.Collections;
using Unity.Jobs;
using Unity.Mathematics;
using Nebukam.ORCA;

public class MyJobifiedCrowd : MonoBehaviour
{

    public Transform[] characters;
    public Transform target;
    public float speed = 3f;

    ORCASimulation m_simulation;
    TransformAccessArray m_transforms;
    JobHandle m_moving;

    void OnEnable()
    {

        m_simulation = new ORCASimulation(AxisPair.XZ, characters.Length);
        m_transforms = new TransformAccessArray(characters);

        AgentSettings settings = AgentSettings.Default;
        settings.maxSpeed = speed * 1.5f;
        settings.timeHorizon = 2f;

        // None of them is ever removed, so the index of an agent is also the one of its character
        foreach (Transform character in characters) { m_simulation.AddAgent(character.position, settings); }

    }

    void Update()
    {

        // Wait for everything that was started during the previous frame
        m_moving.Complete();
        m_simulation.Complete();

        // 1. Tell where everyone would like to go
        JobHandle steering = new SteerJob
        {
            target = target.position,
            speed = speed,
            positions = m_simulation.positions,
            prefVelocities = m_simulation.prefVelocities
        }.Schedule(characters.Length, 64);

        // 2. Once that's done, do a step
        JobHandle step = m_simulation.Schedule(Time.deltaTime, steering);

        // 3. Once that's done, move characters
        m_moving = new MoveJob { positions = m_simulation.positions }.Schedule(m_transforms, step);

        // Now, rather than when Unity feels like it
        JobHandle.ScheduleBatchedJobs();

    }

    void OnDisable()
    {
        m_moving.Complete();
        m_simulation.Dispose();
        m_transforms.Dispose();
    }

    [BurstCompile]
    struct SteerJob : IJobParallelFor
    {

        public float3 target;
        public float speed;
        [ReadOnly] public NativeArray<float3> positions;
        [WriteOnly] public NativeArray<float3> prefVelocities;

        public void Execute(int index)
        {
            // Slow down when getting close
            float3 toTarget = target - positions[index];
            prefVelocities[index] = math.normalizesafe(toTarget) * math.min(speed, math.length(toTarget));
        }

    }

    [BurstCompile]
    struct MoveJob : IJobParallelForTransform
    {

        [ReadOnly] public NativeArray<float3> positions;

        public void Execute(int index, TransformAccess transform)
        {
            transform.position = positions[index];
        }

    }

}
```

> The *Crowd* [sample](Installation#samples) goes one step further: its 10,000 agents don't even have a GameObject, a job prepares the matrices they are rendered with.

## Adding & removing agents
An agent keeps the same index for as long as it exists, no matter what happens to the others. When it's removed, its place stays there, unused, until another agent takes it.

As a result, there may be more items in the arrays than there are agents, and nothing tells which ones are unused. So once you start to remove agents, keep the ones you have in a list, in the same order as your characters:

```CSharp
NativeList<AgentId> m_agents; // new NativeList<AgentId>(Allocator.Persistent)
TransformAccessArray m_transforms;

void Add(Transform character)
{
    m_moving.Complete();
    m_agents.Add(m_simulation.AddAgent(character.position));
    m_transforms.Add(character);
}

void Remove(int i)
{
    m_moving.Complete();
    m_simulation.RemoveAgent(m_agents[i]);
    m_agents.RemoveAtSwapBack(i);
    m_transforms.RemoveAtSwapBack(i);
}
```

Then go through that list in the jobs that care about characters:

```CSharp
[BurstCompile]
struct MoveJob : IJobParallelForTransform
{

    [ReadOnly] public NativeArray<AgentId> agents; // m_agents.AsArray()
    [ReadOnly] public NativeArray<float3> positions;

    public void Execute(int i, TransformAccess transform)
    {
        transform.position = positions[agents[i].index];
    }

}
```

> Jobs that only write preferred velocities don't need any of that, as giving one to an agent that doesn't exist is harmless. Schedule them over the whole array, with `positions.Length`.

## Raycasts
[Rays](Raycast) can be written by a job, and what they hit read by another one. The same goes for them, with `ScheduleRaycasts` :

```CSharp
JobHandle casting = simulation.ScheduleRaycasts(rays, hits, aiming);
JobHandle reacting = new ReactJob { hits = hits }.Schedule(hits.Length, 64, casting);
```

## Rules to live by
- **Complete your own jobs before anything else.** The simulation waits for its jobs, not for yours: it doesn't know about the ones that read its results. That's why `m_moving.Complete()` comes first in all of the above.
- **Call `Complete` before reading an array from the main thread.** Unlike `GetPosition` & co, arrays don't wait for the running step by themselves.
- **Don't keep the arrays.** Get them from the simulation each time you need them: adding an agent may replace them with larger ones.
- **Say what you only read**, with `[ReadOnly]`. Jobs can then read the same array at the same time.

Break one of these and Unity lets you know, at least in the editor:

| What it says | What to do |
| :--- | :--- |
| *The previously scheduled job ... writes to the ... You must call JobHandle.Complete()* | You're reading an array, or the hits of your rays, while a step is running. Call `Complete` on the simulation first. |
| *The previously scheduled job ... reads from the ...* | One of your jobs is still running. Complete it before changing anything, or make the step depend on it. |
| *The ... has been deallocated* | You've kept an array from before agents were added. |
