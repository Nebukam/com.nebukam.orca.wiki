# Agent

> [!NOTE]
> This page is about version 2. For version 1, see [what it was saying back then](https://github.com/Nebukam/com.nebukam.orca/wiki/Agent/fa7e8fc0d91135ea09ad6b0e9a6b0e76559bff6b) and the [archive/v1](https://github.com/Nebukam/com.nebukam.orca/tree/archive/v1) branch.

(See ["Add agents to the simulation"](Getting-Started#add-agents-to-the-simulation))

### What's an Agent?
An agent represents a single moving entity within the simulation. It has a _preferred velocity_ which the simulation is going to use as a base for various maths in order to find its actual _velocity_, which represents the agent's attempt at avoiding collision with other agents and [obstacles](Obstacle) within the simulation.

Agents aren't objects. They're made of a few values that live inside the simulation, and what you get when you add one is an `AgentId`: a handle to give back to the simulation each time you have something to ask or to tell about that agent.

```CSharp
AgentId agent = simulation.AddAgent(transform.position, settings);

simulation.SetPrefVelocity(agent, transform.forward * 2f);
Vector3 position = simulation.GetPosition(agent);

simulation.RemoveAgent(agent);
```

> An `AgentId` is valid until its agent is removed. `simulation.Exists(agent)` tells whether that's still the case, and using one that isn't valid anymore throws an exception. It never ends up designating another agent.

---
## What you read & write

#### `position`
`GetPosition`, `SetPosition`  
Where the agent is. In 3D, that's where its feet are.
> While the simulation updates it at each step, you can set it at any time, whether to teleport an agent or because something else moved it.

The simulation only moves agents on its plane, it never changes their elevation (i.e, Z if you selected simulation over XY, Y if you selected XZ). If your ground isn't flat, following it is up to you:

```CSharp
Vector3 position = simulation.GetPosition(agent);
position.y = GroundHeight(position); // Terrain.SampleHeight, a raycast...
simulation.SetPosition(agent, position);
```

#### `prefVelocity`
`GetPrefVelocity`, `SetPrefVelocity`  
The preferred velocity of the agent, in units per second. This is the 'ideal,' desired velocity, the one it would have if it was alone.
> It's kept until you change it: an agent doesn't stop by itself once it has reached its goal. New agents don't have any: they stay where they are, and only move to make way for others.

#### `velocity`
`GetVelocity`, `SetVelocity`  
The simulated, collision-free velocity of the agent.
> This one is updated by the simulation at each step. Setting it manually only makes sense for agents [you move yourself](#navigationenabled), as this is what others look at to anticipate where an agent is going.

---
## Settings
Everything else is in `AgentSettings`. Start from `AgentSettings.Default` rather than from an empty one, in which everything is zero: that's an agent without any size nor speed.

The default values are the ones of version 1, and they're seldom what you need. For actual characters, here is a better place to start from:

```CSharp
// Someone walking at 2 units per second, if a unit is a meter
const float speed = 2f;

AgentSettings settings = AgentSettings.Default;
settings.radius = 0.4f;
settings.radiusObst = 0.4f;
settings.height = 1.8f;
settings.maxSpeed = speed * 1.5f;
settings.maxNeighbors = 10;
settings.timeHorizon = 2f;
settings.neighborDist = 2f * speed * settings.timeHorizon;
settings.timeHorizonObst = 1f;
```

Agents don't have to share the same settings, and these can be changed at any time with `SetSettings`.

> Nothing beats trying a few values while the game is running. `AgentSettings` can be edited in the inspector if you make it a public field of your component, all that's left to do is to give it to `SetSettings` again.

### How much space it takes

![Seen from above, two agents stay apart by the sum of their radii, and an agent stays away from an obstacle by its radiusObst plus the thickness of the obstacle. Seen from the side, the height of an agent goes up from its position, and whatever is above that is ignored.](images/sizes.svg)

#### `radius`
*Default: 0.5*  
The radius of the agent when resolving agent-agent collisions. Two agents stay apart by the sum of their radii.  
**How to choose** : half the width of your character. Add a bit of margin if its arms go through others.

#### `radiusObst`
*Default: 0.5*  
The radius of the agent when resolving agent-obstacle collisions.  
**How to choose** : same as `radius`. If agents hesitate in front of your doorways, make it smaller: they need twice that to go through, and about 3 times that to go through without slowing down.

> Another way to look at the two radii is: `radiusObst` represents the actual, incompressible radius of an agent, while `radius` is more like a "personal space" other agents will be respectful of. Generally there is no reason to have different values here, although it can lead to very interesting results to play with both.

#### `height`
*Default: 0.5*  
The height of the agent, going up from its position. Agents and obstacles that don't overlap vertically ignore each other, which is what you want on both sides of a bridge.  
**How to choose** : the height of your character. The default value is quite low for 3D projects: agents may ignore each other on a slope, and [rays](Raycast#why-isnt-my-ray-hitting-anything) go above them. In 2D, as long as everything is at the same elevation, leave it alone.

### How it moves

#### `maxSpeed`
*Default: 20*  
The maximum speed of the agent, even if you ask for more.  
**How to choose** : about 1.5 times the speed of its preferred velocity.

> In order to solve the simulation, it can sometimes be helpful for some agent to speed up their movement temporarily (to unblock a situation). This is _how much_ faster they can go. Without any room above the preferred velocity, crowds are a bit slower to sort themselves out. With too much of it, someone who was walking may suddenly dash to get out of the way: if you leave the default value, that's at 20 units per second.

### Who it looks at

#### `maxNeighbors`
*Default: 15*  
The maximum number of neighbors this agent accounts for, closest first.  
**How to choose** : between 5 and 10.

> With two groups of a hundred agents going through each other, nobody overlaps from 5 neighbors up. At 2, some do. At 0, the agent doesn't avoid anyone anymore (others still avoid it). On the other end, going above 10 doesn't make anything better, it only takes longer. It's the first thing to look at when you have [performance](#what-about-performance) in mind.

#### `neighborDist`
*Default: 20*  
How far this agent looks for others to avoid, starting from its edge: the ones it considers have their center within `radius + neighborDist` of its own.  
**How to choose** : `2 * speed * timeHorizon`. That's the distance between two agents who run into each other that many seconds later, so there is no point in looking further. In a packed crowd it hardly matters, `maxNeighbors` is reached way before.

### When it reacts

#### `timeHorizon`
*Default: 15*  
How long in advance, in seconds, this agent reacts to other agents.  
**How to choose** : 2 is a good start, then stay between 1 and 5. The lower, the more reckless; the higher, the more timid.

![The same two agents walking towards each other, with different values. With half a second, they turn by 24 degrees when they are 1.6 units apart. With one second, by 13 degrees when they are 3.4 units apart. With two seconds, by 6 degrees when they are 7.2 units apart.](images/time-horizon.svg)

> When it's too low, agents only turn at the last moment, and a lot. In a crowd they get in each other's way: around 0.5, they can spend a third of their time waiting for someone to move.
>
> When it's too high, they see trouble everywhere. An agent heading straight to someone who doesn't move slows down to `distance / timeHorizon`: with the default value, it's already down to half a unit per second when there are still 8 units to go, and needs more than a minute to walk the rest.

#### `timeHorizonObst`
*Default: 1.2*  
Same thing, for obstacles.  
**How to choose** : between 0.5 and 1. Obstacles don't move, there is no need to see them coming from far away. Higher values make agents slow down in front of walls, and hesitate at doorways.

> [!WARNING]
> Keep both of them above the duration of your longest step. That's as far as collisions are avoided, so an agent can go right through a wall during a longer one. Unity doesn't let `Time.deltaTime` go above a third of a second, unless you changed it in the project settings. If you use [`TryComplete`](Getting-Started#schedule-then-trycomplete), steps can be longer than that.

---
### Flags

#### `layerOccupation`
*Default: `ORCALayer.ANY`*  
The layers on which this agent is physically present, and affects other agents' navigation.

#### `layerIgnore`
*Default: `ORCALayer.NONE`*  
The layers this agent ignores. One that isn't ignored is enough: an agent that is on both `L1` and `L2` is still avoided by someone who ignores `L1`.

It only works one way. Here the guards get out of the way of the king, who doesn't care about them:

```CSharp
const ORCALayer guards = ORCALayer.L1;

AgentSettings guard = AgentSettings.Default;
guard.layerOccupation = guards;

AgentSettings king = AgentSettings.Default;
king.layerIgnore = guards;
```

#### `navigationEnabled`
*Default: `true`*  
Whether this agent is moved by the simulation. When it's not, its position and velocity are yours to update, and others still avoid it.  
That's how you bring in the player, a vehicle, or anything else that moves by its own means:

```CSharp
// When adding it
AgentSettings settings = AgentSettings.Default;
settings.navigationEnabled = false;
AgentId player = simulation.AddAgent(playerTransform.position, settings);

// Before each step
simulation.SetPosition(player, playerTransform.position);
simulation.SetVelocity(player, playerVelocity);
```

> Don't leave the velocity out! It's the only way for others to know where it's going. Without it, they only start to move once it's on them.

#### `collisionEnabled`
*Default: `true`*  
Whether other agents and [raycasts](Raycast) see this agent at all.
> If disabled, it basically means "avoid other agents, but they won't avoid you".

---
## When something looks off

#### They stop in front of a wall
ORCA only takes care of what is right in front of agents, it doesn't look for another way. Have their preferred velocity follow a path, from a NavMesh, A* or a vector field.

#### They're stuck face to face, or all together in the middle
That's what happens when everything is perfectly symmetric. Two agents walking right at each other have no reason to go left rather than right, so they both stop. And the test everybody starts with, identical agents on a circle who all go to the opposite side, is the worst you can think of: they push as hard from all directions, and end up holding each other like the stones of an arch.

Real situations are seldom that perfect. If yours are, make agents a bit different from each other: 20% more or less on their radius and speed is enough, as long as their [timeHorizon](#timehorizon) isn't much higher than 2. If there are only two of them, a tiny bit of noise on their preferred velocity does the trick.

#### They shake once they've reached their goal
Their preferred velocity is too high for what's left to go, so they go past it, come back, and so on. Slow down when getting close:

```CSharp
Vector3 toGoal = goal - position;
simulation.SetPrefVelocity(agent, Vector3.ClampMagnitude(toGoal, speed));
```

#### They go through each other
Either they aren't at the same [height](#height), or one of the [flags](#flags) is in the way. If it only happens in packed crowds, have a look at [maxNeighbors](#maxneighbors).

---
## What about performance?
You'll need quite a lot of agents before you have to care. When you do, this is what makes a step longer:
- The number of agents, obviously.
- `maxNeighbors`. At 30 rather than 10, steps are 1.5 to 2 times longer.
- `maxSpeed * timeHorizonObst`, if there are lots of obstacles. That's how far agents look for them past their `radiusObst`, and the default values make it 24 units.
- `neighborDist`, in sparse crowds.

If it's *your* code that takes too long, it's time to [do it from jobs](Using-Jobs).
