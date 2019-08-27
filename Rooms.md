Give a room a `getPublicRating` function to determine how public it feels to an NPC, from 0 for a private room, to 10 for a podium in a busy thoroughfare. This can be done dynamically, perhaps depending on the number of people in the room.

It defaults to 5 if absent, but if this room is located inside another, it will use that value (and so on recursively).