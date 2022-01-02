ORCA stands for *Optimal Reciprocal Collision Avoidance*. It's primarily used in robotics but is also of tremendous value for agent navigation in a game or any interactive product with moving agents that aren't supposed to collide with each other, or with obstacles on their way.

### Long story short
ORCA takes a group of dynamic agents (each with his own radius and prefered velocity), static & dynamic obstacles, and runs a simulation to find out what's the optimal velocity for each agent so they avoid colliding with each other, as well as avoiding obstacles in their way.

    NEED VISUAL

As the name says, it's about avoiding collision, so there is no physics involved in the simulation, and it's not a pathfinding solution either.  
While it can be used without pathfinding, the prefered velocity of an agent still needs to point toward a goal.