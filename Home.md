# Parameters:

**Session ID**: The current game ID that appears in the output, you can
reset them by setting this to 0

**Approach Probability/Circle Probability/Static Probability**: allows you
to change the behaviour chance of the three types, these all default to
0.33 for equal chance of each. [0-1]

**Health Decrease**: Amount taken off health per second.

**Health Increase**: Amount added to health per click (this is multiplied by
the butterfly toxicity)

**Max Population**: Maximum butterflies visible on screen.

**Starting Population**: Number of butterflies you start with.

**New Butterfly Chance**: Chance (per frame I think) of a new butterfly
being created.

**Butterfly Speed**: Speed that the butterflies move.

**Flap Speed**: Speed of the wing flaps.

**Max Appearance Depth**: Maximum distance from the virtual camera in
centimetres that the butterflies appear at (negative values).

**Min Appearance Depth**: Minimum distance in centimetres from the virtual
camera that the butterflies appear at (negative values).

**Path Variation Degrees**: The butterfly path is defined as a 3D line from
the initial appearance position to the centre of the camera, we add a
small random rotation to this so they don't all fly directly towards the
viewer.

**Circle Speed**: The speed that the butterflies rotate through their
circular path.

**Circle Timeout Seconds**: How long in seconds the butterflies appear for
(this also applies to the static ones).

**Hit Leeway Pixels**: Adds extra distance in pixels that is considered a
"hit" around the butterfly to make it easier.

**Butterfly wing size CM**: The size of the wings in centimetres.

**Butterfly ambient light** [0-1] Boosts the lighting from all directions, so lights up the underside of the butterflies.

**Butterfly opacity** from 0 (totally invisible) to 1 (as it was before) - this gives you a control over the overall transparency.

**Moving plants** 0/1 to turn them off or on - this removes them completely.

