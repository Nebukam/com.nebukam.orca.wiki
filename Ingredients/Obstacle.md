# Obstacle

> [!NOTE]
> This page is about version 2. Version 1 is on the [archive/v1](https://github.com/Nebukam/com.nebukam.orca/tree/archive/v1) branch.

### What's an Obstacle?
An obstacle is a line that [agents](Agent) can't go through: a wall, the outline of a building, the limits of an area... It's made of points, and that's all there is to it: no collider is involved, the simulation only knows about what you give it.

```CSharp
var points = new float3[]
{
    new float3(-1f, 0f, -1f),
    new float3( 1f, 0f, -1f),
    new float3( 1f, 0f,  1f),
    new float3(-1f, 0f,  1f)
};

ObstacleId crate = simulation.AddObstacle(points);
```

The `ObstacleId` you get is what you need to change that obstacle later on. If it never changes, you can forget about it.

```CSharp
simulation.SetObstaclePoints(crate, otherPoints); // there can be more or less of them than before
simulation.SetObstacleSettings(crate, settings);
simulation.RemoveObstacle(crate);
```

> Points are in world space. If you have them as `Vector3`, `System.Array.ConvertAll(vectors, v => (float3)v)` makes them acceptable.

---
## The order of points matters
Each point is linked to the next one, and **agents only see a line when they're on its right**. When they're on its left, it's as if it wasn't there.

Everything else follows from that:

![Counter-clockwise points make a solid shape: agents can't get in. Clockwise points make a room: agents can't get out. Two points make a wall that blocks both sides. With edge, an open path only blocks the agents coming from its right.](images/winding.svg)

- **Counter-clockwise, it's solid.** The outside is on the right of each line, so agents stay out of it. That's what you need for a crate, a pillar or a building.
- **Clockwise, it's inside out.** Agents that are inside can't get out. That's how you keep everyone in a room or within the limits of a level.
- **With two points, it's a wall.** It goes one way then back, so it blocks both sides. The order doesn't matter here.
- **With `edge`, it's an open path.** The last point isn't linked to the first one, and only the right side blocks agents. That makes it a one-way door, or a ledge one can jump from but not climb.

### Clockwise... seen from where?
- On the **XZ** plane, it's seen from above, with X to the right and Z up.
- On the **XY** plane, it's the way you see it in a 2D view, with X to the right and Y up.

If you don't know which way your points go, since they come from a tool or from the player, you can check:

```CSharp
// On the XZ plane. For XY, replace each z with y.
static bool IsCounterClockwise(float3[] points)
{
    float area = 0f;
    for (int i = 0; i < points.Length; i++)
    {
        float3 a = points[i], b = points[(i + 1) % points.Length];
        area += a.x * b.z - a.z * b.x;
    }
    return area > 0f;
}
```

...and turn them around when they're the wrong way:

```CSharp
if (!IsCounterClockwise(points)) { System.Array.Reverse(points); }
```

> It's quite easy to spot when playing: if agents walk into a building then can't get out of it, its points are clockwise.

---
## Settings
These are in `ObstacleSettings`. As for agents, start from `ObstacleSettings.Default`.

```CSharp
ObstacleSettings settings = ObstacleSettings.Default;
settings.thickness = 0.2f;
settings.height = 3f;

ObstacleId wall = simulation.AddObstacle(points, settings);
```

#### `thickness`
*Default: 0*  
The distance agents keep from the line, in addition to their own [radiusObst](Agent#radiusobst). It saves you from drawing both sides of a thin wall.

#### `baseline`, `height`
*Default: 0 and 1*  
The elevation of the bottom of the obstacle, and how far it goes up from there. [Agents](Agent#height) that are entirely above or below ignore it.
> Only the baseline counts, the elevation of the points themselves is ignored. If your building is on a hill, set its baseline accordingly.

#### `edge`
*Default: `false`*  
Whether the points are an open path rather than a closed shape, see [above](#the-order-of-points-matters).

#### `layerOccupation`
*Default: `ORCALayer.ANY`*  
The layers this obstacle is on. Agents and raycasts who ignore all of them go through it: that's one way to have a door that only some of them can use.

#### `collisionEnabled`
*Default: `true`*  
Whether agents and raycasts see this obstacle at all. Set it to `false` to open a door, rather than removing the obstacle and adding it back.

---
## Static or dynamic?
```CSharp
ObstacleId door = simulation.AddObstacle(points, isDynamic: true);
```

Agents avoid both of them the same way, and both of them can be changed. What differs is who they're stored with: as soon as an obstacle changes, the simulation has to process all the ones of the same kind again. [Raycasts](Raycast#filter) can also tell them apart.

So, keep the few ones that change often away from the rest of the scenery by making them dynamic. Everything else is better off static.

## Moving an obstacle
Give it its new points. If it follows a GameObject, keep the original ones around, and have its transform do the maths:

```CSharp
public Vector3[] localPoints;

float3[] m_worldPoints;
ObstacleId m_obstacle;

void MoveObstacle()
{
    for (int i = 0; i < localPoints.Length; i++)
    {
        m_worldPoints[i] = transform.TransformPoint(localPoints[i]);
    }
    m_simulation.SetObstaclePoints(m_obstacle, m_worldPoints);
}
```

> [!WARNING]
> **Obstacles don't push.** Agents never walk into them, wherever they are, but they don't see them coming either. When an obstacle comes at agents who aren't already on their way out, it goes right over them, no matter how slow it is. They end up inside, where they don't see it anymore, and walk out of it as if it wasn't there.

So, moving obstacles are fine for things such as doors, or crates that are moved once in a while. For something that agents have to get out of the way of, like a vehicle, use [an agent you move yourself](Agent#navigationenabled) instead: they'll see it coming.

---
## Good to know
- **Agents need some room to go through.** They can't when an opening is narrower than twice their `radiusObst`, and they slow down when there is barely more than that. Make it 3 times their `radiusObst` to be comfortable.
- **Obstacles can overlap**, so a building made of several boxes is fine. On the other hand, avoid lines that cross within a same obstacle, as well as acute angles in the ones that aren't convex.
- **No need to repeat the first point at the end**, shapes are closed for you. It doesn't hurt if you do.
- **Long lines are fine.** Version 1 needed them to be cut into smaller ones, that's not the case anymore.
- **Starting inside a solid obstacle isn't a problem**: agents don't see it from there, they walk out.
