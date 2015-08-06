In a piece of origami being folded, we can decide if a pair of polygons connected at a crease have folded toward or away from each other with respect to a crease pattern.

Each polygon in a crease pattern has a normal facing up ({0, 0, 1}) or down ({0, 0, -1}). We can "correct" for any down-facing normals in the crease pattern by taking -normal.

[[images/crease-direction.png]]

I think if the distance between the two up normals is less than the distance between the two down normals
the polygons have folded toward each other and otherwise they have folded away. Note each pair of up and down normals for each polygon can be centered anywhere on the polygon so long as the share the same center.

I'm betting this makes sense because the normal points calculated lie on a shifted-up, scaled-down and shifted-down, scaled-up version of the original polygons. It seems clear that the scaled up version is going to have a greater distance between up normals than down normals in the case of a valley fold.