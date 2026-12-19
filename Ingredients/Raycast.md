# Raycast

> [!NOTE]
> This page is about version 2. Version 1 is on the [archive/v1](https://github.com/Nebukam/com.nebukam.orca/tree/archive/v1) branch.

### What's a Raycast?
A raycast finds out what is in a given direction: the first [agent](Agent) and the first [obstacle](Obstacle) on the way. It's the same idea as the physics one, except that it only knows about what is in the simulation, and that it's done on multiple threads, many rays at once.

That makes it handy to know whether someone can see someone else, to look for a target, or to check that the way is clear.

---
## Casting rays
Rays come in an array, and what they hit goes in another one of the same length: `hits[i]` is the result of `rays[i]`.

```CSharp
using UnityEngine;
using Unity.Collections;
using Nebukam.ORCA;

public class MyRaycasts : MonoBehaviour
{

    ORCASimulation m_simulation;
    NativeArray<ORCARaycast> m_rays;
    NativeArray<ORCARaycastHit> m_hits;

    void OnEnable()
    {

        m_simulation = new ORCASimulation(AxisPair.XZ);
        m_simulation.AddAgent(transform.position + transform.forward * 5f);

        // Keep them from one frame to the next rather than allocating new ones each time
        m_rays = new NativeArray<ORCARaycast>(1, Allocator.Persistent);
        m_hits = new NativeArray<ORCARaycastHit>(1, Allocator.Persistent);

    }

    void Update()
    {

        // Both the step and the rays of the previous frame are over from there
        m_simulation.Complete();

        if (m_hits[0].hitAgent) { Debug.DrawLine(transform.position, m_hits[0].agentPoint, Color.red); }

        // Start a step, then cast rays
        m_simulation.Schedule(Time.deltaTime);

        m_rays[0] = new ORCARaycast(transform.position, transform.forward, 20f);
        m_simulation.ScheduleRaycasts(m_rays, m_hits);

    }

    void OnDisable()
    {
        m_simulation.Dispose(); // first, as it waits for the rays to be over
        m_rays.Dispose();
        m_hits.Dispose();
    }

}
```

Rays are cast in the background, like everything else, so `hits` are there once the simulation is completed. Don't touch either of the two arrays in the meantime.

> If a step is running, rays wait for it and see everything as it is **at the end of that step**. If there isn't any, they see everything as it is now. That's why they're cast after `Schedule` rather than before: what they hit is in line with the positions you read once everything is over.

You don't have to wait for the next frame if you need the answer right away, as long as you don't mind waiting for it:

```CSharp
rays[0] = new ORCARaycast(origin, direction, distance);
simulation.ScheduleRaycasts(rays, hits);
simulation.Complete();

if (hits[0].anyHit) { Debug.Log("There's something over there!"); }
```

> However you do it, cast all your rays at once. A thousand of them in a single call is a lot faster than a thousand calls, as the simulation has to get ready for each call.

---
## What you ask for

#### `origin`, `direction`, `distance`
Where the ray starts, where it goes, and how far. The direction doesn't have to be normalized.

#### `filter`
*Default: `RaycastFilter.ANY`*  
What to look for: `AGENTS`, `OBSTACLE_STATIC`, `OBSTACLE_DYNAMIC`, `OBSTACLES` for both kinds, or any combination of them. If all you need is agents, say so, it saves the simulation from looking for the rest.

#### `layerIgnore`
*Default: `ORCALayer.NONE`*  
The layers to go through. It works the same way as for [agents](Agent#layerignore).

#### `twoSided`
*Default: `false`*  
Whether to also hit what is seen from behind, that is:
- obstacles, on [the side that agents can walk through](Obstacle#the-order-of-points-matters),
- the agent the ray starts in, if any.

The last one is why you can cast a ray from the position of an agent without it hitting that very agent.

```CSharp
var ray = new ORCARaycast(origin, direction, 20f, RaycastFilter.AGENTS);
ray.layerIgnore = ORCALayer.L1;
```

---
## What you get

![A ray goes through a wall, then through two agents. The point where it enters the wall and the point where it enters the first agent are both reported. The second agent isn't.](images/raycast.svg)

#### `hitAgent`, `agent`, `agentPoint`
Whether an agent was hit, which one, and where.

#### `hitObstacle`, `obstacle`, `obstaclePoint`
Same thing for obstacles.

#### `anyHit`
Whether anything was hit at all.

> [!WARNING]
> **A wall doesn't hide what is behind it.** The closest agent and the closest obstacle are both reported, whichever comes first. To know which one that is, compare how far they are.

Here is how to know whether the ray reached someone, or if there is something in between:

```CSharp
static bool CanSee(ORCARaycast ray, ORCARaycastHit hit, AgentId target)
{

    // Nobody, or somebody else who's in the way
    if (hit.agent != target) { return false; }

    // Is there a wall before?
    float toAgent = math.distance(ray.origin, hit.agentPoint);
    float toWall = math.distance(ray.origin, hit.obstaclePoint);
    return !hit.hitObstacle || toAgent < toWall;

}
```

---
## Why isn't my ray hitting anything?
- **It's too high.** That's the most likely reason in 3D. A ray goes flat at the elevation of its origin, whatever its direction, and only hits what is at that height. By default, agents are half a unit high and obstacles one unit: a ray that starts from the eyes of a character goes above everyone. Either cast it from the ground, or give agents and obstacles their actual [height](Agent#height).
- **You're looking at the results too early**, or too late. They're there after `Complete`, and until you cast these rays again.
- **It's looking for nothing.** `new ORCARaycast { origin = ... }` leaves its `filter` to `NONE`. Use the constructor, with parentheses, or set it yourself.
- **It's not meant to**: have a look at the `filter`, at `layerIgnore`, and at the [collisionEnabled](Agent#collisionenabled) of what it's supposed to hit.
- **It comes from the wrong side** of an obstacle, see `twoSided`.

A couple of other things that may surprise you:
- Agents are hit on their `radius`, not on their `radiusObst`.
- Obstacles are hit on their actual line, regardless of their `thickness`.
