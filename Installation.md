> [!IMPORTANT]
> This page is about version 2. If you have to stay on version 1, jump to [Staying on version 1](#staying-on-version-1).

## Before you start
You need:
- **Unity 6**, or anything newer.
- **[Git](https://git-scm.com/downloads)** on your computer. Unity relies on it to get packages from git urls.

...and that's all: no more dependency resolver.

## Installing this package
1. Open Unity's package manager ( *Window > Package Management > Package Manager*, or *Window > Package Manager* in Unity 6.0 )
2. Click on the `+` icon ( *top left of the window* )
3. Select `Install package from git URL`
4. Paste this package's git url in the field ( *i.e `https://github.com/Nebukam/com.nebukam.orca.git`* ) and press `Install`
5. Wait for it... Done!

See [Unity's Package Manager](https://docs.unity3d.com/Manual/upm-ui-giturl.html) for more info on how to install packages from git urls.

## Samples
Once the package is installed, select it in the package manager: the `Samples` tab lists them, and tells what each one is about. The ones you import are copied in the `Assets/Samples` folder of your project.

They're a good way to see what it looks like before writing anything: open the scene of a sample, press play, then have a look at its script.

## Updating
Unity sticks to what it got the day you installed the package, and won't tell you when there's something new. Press `Update` in the package manager to get the latest version.

If you'd rather choose which version you get, add a `#` followed by one of the [releases](https://github.com/Nebukam/com.nebukam.orca/releases) at the end of the url.

---
## Coming from version 1
1. Install version 2 as explained above. It takes the place of version 1.
2. **N:Common** and **N:JobAssist** aren't needed anymore, and neither is the **Git Dependency Resolver**, unless you have another package that relies on them. Remove the resolver last: it uninstalls what isn't used anymore by itself.
3. Update your code. Pretty much everything has a new name, here is [what became of what](https://github.com/Nebukam/com.nebukam.orca#upgrading-from-v1).

> If you use [N:Beacon.ORCA](https://github.com/Nebukam/com.nebukam.beacon-orca), stay on version 1: that's the one it was made for.

> Agents avoid each other the way they did, apart from a few cases that used to go wrong, such as two of them at the exact same position. They're better behaved around obstacles, as [a few issues](https://github.com/Nebukam/com.nebukam.orca/blob/main/CHANGELOG.md) were fixed there.

## Staying on version 1
Version 1 is still there, on the [archive/v1](https://github.com/Nebukam/com.nebukam.orca/tree/archive/v1) branch. To make sure that's what you get, add `#1.1.9` at the end of the url:

```
https://github.com/Nebukam/com.nebukam.orca.git#1.1.9
```

That one still needs the [Git Dependency Resolver For Unity](https://github.com/mob-sakai/GitDependencyResolverForUnity) to be installed first.

Its documentation is in the history of this wiki:
- [Installation](https://github.com/Nebukam/com.nebukam.orca/wiki/Installation/fa7e8fc0d91135ea09ad6b0e9a6b0e76559bff6b)
- [Getting Started](https://github.com/Nebukam/com.nebukam.orca/wiki/Getting-Started/fa7e8fc0d91135ea09ad6b0e9a6b0e76559bff6b)
- [Agent](https://github.com/Nebukam/com.nebukam.orca/wiki/Agent/fa7e8fc0d91135ea09ad6b0e9a6b0e76559bff6b)

---
## Troubleshooting

#### *No 'git' executable was found*
Git isn't installed, or Unity doesn't know about it yet. [Install it](https://git-scm.com/downloads), then restart Unity **and** the Unity Hub.

#### *The type or namespace name 'Nebukam' could not be found*
Chances are your scripts have their own [assembly definition](https://docs.unity3d.com/Manual/assembly-definition-files.html). Add `Nebukam.ORCA` to its references, as well as `Unity.Mathematics`. If you [write jobs](Using-Jobs), you'll need `Unity.Collections` and `Unity.Burst` too.

#### *The type or namespace name 'ORCABundle' could not be found*
Same thing for `AgentGroup`, `ObstacleGroup`, `RaycastGroup`... These are from version 1. Either [update your code](#coming-from-version-1), or [go back to version 1](#staying-on-version-1).

#### *Leak Detected : Persistent allocates ... individual allocations*
A simulation wasn't disposed. See [Create the simulation](Getting-Started#create-the-simulation).

---
## If everything fails...
Open an [issue on git](https://github.com/Nebukam/com.nebukam.orca/issues), I'll check if the problem is on my end!
