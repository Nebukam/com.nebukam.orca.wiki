# Agent

(See ["Add agent to a simulation"](https://github.com/Nebukam/com.nebukam.orca/wiki/Getting-Started#add-agents-to-the-simulation))

### What's an Agent?
An agent represent a single moving entity within the simulation. It has a _desired velocity_ which the simulation is going to use as a base for various maths in order to find a _final velocity_, which represent an agent' attempt at avoiding collision with other agents and [obstacles](Obstacles) registered within the simulation.

An agent is a two-part data object.
The first one is a managed object, `Agent`, that the simulation read from _before_ running a step, and writes to after the simulation step is complete. The relevant data is captured into an `AgentData` struct (to enable thread safety within the job system).
> This matters because it means any update done to an agent while a simulation step is running will only be reflected in the next step.


## Agent.cs 

TBD
