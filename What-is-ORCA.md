> [!NOTE]
> This page is about version 2. Version 1 is on the [archive/v1](https://github.com/Nebukam/com.nebukam.orca/tree/archive/v1) branch.

ORCA stands for *Optimal Reciprocal Collision Avoidance*. It's primarily used in robotics but is also of tremendous value for agent navigation in a game or any interactive product with moving agents that aren't supposed to collide with each other, or with obstacles on their way.

> ### **Long story short**
> ORCA takes a group of agents (each with its own radius and preferred velocity) as well as obstacles, and finds out what's the optimal velocity for each agent so they avoid colliding with each other, and with the obstacles in their way.

![Twelve agents on a circle, each of them going to the opposite side. Their paths bend around each other, and around a block in the middle.](images/orca.svg)

*Everyone goes to the opposite side of the circle. This isn't a drawing: the paths come from an actual simulation.*

As the name says, it's about avoiding collision, so there is no physics involved in the simulation, and it's not a pathfinding solution either.  
While it can be used without pathfinding, the preferred velocity of an agent still needs to point toward a goal.

---

# How does it work?

At each step, for each agent:

1. You tell where it would like to go, and how fast. That's its *preferred velocity*.
2. The simulation looks at who and what is around. Each neighbor and each obstacle rules out some velocities: the ones that would end in a collision within the next few seconds.
3. Out of the ones that are left, the agent gets the closest to its preferred velocity. That's the *optimal* part. If there is none left, which is what happens when it gets really crowded, it gets the least bad one.

The *reciprocal* part is what makes it look natural. Everybody does the same thing at the same time, so each agent only does half of the effort, and counts on the other one for the other half. Nobody has to be told who goes left and who goes right.

If you want the maths, they are the ones of the [RVO2 Library](https://gamma.cs.unc.edu/RVO2/), explained in [the original paper](https://gamma.cs.unc.edu/ORCA/).

---

# Features
**The simulation is implemented using Unity's Job System & Burst**, and does next to nothing on the main thread: see [how long a step takes](https://github.com/Nebukam/com.nebukam.orca#performance).  
It occurs on a planar coordinate system (by default XY), though it can be used for 3D projects (XZ) as well.

Notable features :
- Multithreaded
- 2D & 3D friendly (XY or XZ simulation planes)
- Include & exclude collision using a layer system
- Height & vertical sorting/exclusion (XY:Z or XZ:Y)
- Dynamic & Static obstacles, of any shape
- Raycasting
- Agents can be read and written from your own jobs

### High level concept
The basic principles are similar to classic physics approach, where entities are registered to a simulation as either static (obstacles) or dynamic (agents). The simulation is updated each frame with a specified timestep, and agents are updated accordingly.

> Be aware this is not a pathfinding solution on its own, and will yield best results when combined with either A* Pathfinding or Vector Fields.

### What it won't do
- **Find the way.** It takes care of what is right in front of agents. One that goes straight into a wall stops there, even if the door is two steps away.
- **Push things around.** Agents move aside by themselves, nobody is ever pushed. That goes for [obstacles that move](Obstacle#moving-an-obstacle) too.
- **Accelerate.** The velocity of an agent can be completely different from one step to the next, as there is no inertia. If that shows, smooth what you do with it.
