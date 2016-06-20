A single-screen room is 10-by-8, horizontally. Multi-screen rooms have to be exact multiples of those values or the camera controller will lose its shit.

Element notes:

LEDGES: These don't do any collision checking when they drop the player, so the tile at their base needs to be unobstructed! Horizontal ledges also drop the player approximately 8px vertically - so they need a 1x2 column's clearance.

COLLISION: Room colliders are a series of bounding boxes created in the inspector. At the current time, there is _no_ custom inspector for RoomCollider, meaning that you have to specify the bounding box's z-depth manually, because Unity is a 3D engine and it expects bounding boxes to exist in 3D space. To do: write a custom inspector for this so that the game handles that behind the scenes and you can just specify a 2D bounding box.

PRIORITY MAPS: Most rooms have one priority box at priority 1. Priority maps don't need to be consistent with each other. If other priorities are needed, go from 1 for the lowest area of the room to progressively higher values for each step of elevation. Like collision, these expect you to specify a size in three dimensions.

DOORS: Doors need to be paired to an opposite-facing door in the adjoining room. Both doors open simultaneously, disabling their collision and letting the player pass through. If the door isn't paired it'll crash the game; if the paired door isn't connected, weird things will happen.