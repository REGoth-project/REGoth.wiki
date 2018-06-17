# Motivation

The current design REGoth is built after is vastly different from how the
original game was built. Over the years it grew much larger than I thought, so
with most building blocks in place and secrets of the engine demystified, we
could go on to refactor a large part of the internal systems.

This is just a proposal, take everything here with a grain of salt. If you have
other ideas, feel free to add them!

# Issues with the current system

The Entity-Component-System is nearly unused. Most logic happens inside the
`LogicController`. Raw entites are just used for rendering. Furthermore, the
original engine and most (every?) bigger engines we have today use some kind of
tree-structure to handle Entites and Sub-Entites ("attachments").

This has become one complete mess and we should do something about it.


# Proposed solution: Split into modules

Instead of doing logic and rendering on the same entities, I propose to decouple
the logic-part into its own module. This module would then expose an interface,
which allows the outside world to interact with it. Such interactions would be
"pick up item X", "attack forward" or "start moving forward". With a clear
interface description, we would not only make the code cleaner, easier to work
with and *should* open up the possiblility to unit test the logic system.
Additionally, Multiplayer should be much easier to implement.

The reason for the ECS (entity-component-system) as it is today was rendering
and update-performance. While I don't see the second one to be an issue,
rendering-performance is still important.  With an Ogre-style approach, we
should be able to have quick rendering, decoupled from the logic-system: In
Ogre, the rendering-part of the engine has its own world, where it stores all
visual representations of the entites in the main world.

At the logic-side, entites can request that such a rendering-entity is created,
moved to a specific location, etc. The rendering-component then doesn't need
anything more from the logic-side and can just draw everything however we want.
In a multiplayer environment we can then just replicate the renderer-state to
the clients while collecting their inputs to update the server-state.

On the logic side of things, we wouldn't need an ECS like it currently implemented
anymore. We could go for a similar approach like the original game did (full-on
OOP) or a relaxed ECS like Unity does (attach "scripts" to entites and call
specific functions on that).


