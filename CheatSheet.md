# Starter script

    import adsk.core, adsk.fusion
    from fscad import *

    def design():
        sphere = Sphere(1)
        sphere.create_occurrence(True, scale=.1)

    def run(_):
        run_design(design, message_box_on_error=False, document_name=__name__)

# 2D
* [`Rect(x, y)`](https://jesusfreke.github.io/fscad/fscad.html#Rect)
* [`Circle(r)`](https://jesusfreke.github.io/fscad/fscad.html#Circle)
* [`Polygon(point1, point2, point3, ...)`](https://jesusfreke.github.io/fscad/fscad.html#Polygon)
* [`RegularPolygon(sides, radius)`](https://jesusfreke.github.io/fscad/fscad.html#RegularPolygon)

# 3D
* [`Box(x, y, z)`](https://jesusfreke.github.io/fscad/fscad.html#Box)
* [`Cylinder(height, radius)`](https://jesusfreke.github.io/fscad/fscad.html#Cylinder)
* `# A Cone`<br>
  [`Cylinder(height, bottom_radius, top_radius)`](https://jesusfreke.github.io/fscad/fscad.html#Cylinder)
* [`Sphere(radius)`](https://jesusfreke.github.io/fscad/fscad.html#Sphere)

# Boolean Operations
* [`Union(component1, component2, ...)`](https://jesusfreke.github.io/fscad/fscad.html#Union)
* [`Intersection(component1, component2, ...)`](https://jesusfreke.github.io/fscad/fscad.html#Intersection)
* [`Difference(component1, component2, ...)`](https://jesusfreke.github.io/fscad/fscad.html#Difference)
* `# groups multiple components together into a single component, but doesn't merge them into a single body like Union`<br>
  [`Combination(component1, component2, ...)`](https://jesusfreke.github.io/fscad/fscad.html#Combination)

# Placement
[`Component.place(x, y, z)`](https://jesusfreke.github.io/fscad/fscad.html#Component-place)
#### Operators:
* `-` minimum
* `~` middle
* `+` maximum
#### Usage:
*        component1.place(~component1 == ~component2, # align the midpoint of component 1 with the midpoint of component 2 in the x axis
                       -component1 == -component2, # align the min point of component 1 with the min point of component 2 in the y axis
                       +component1 == +component2) # align the max point (top) of component 1 with the max point of component 2 in the z axis
* with offsets

        component1.place((~component1 == ~component2) + 10, # align the midpoints, with an additional offset of 10
                         (-component1 == -component2) - 2, # align the min points, with an additional offset of -2
                         (+component1 == +component2) + 1) # align the max points, with an additional offset of 1

* place at a specific numeric location

        component1.place(~component1 == 10, # place the mid x point at x=10
                         -component1 == 5, # place the min y point at y=5
                         +component1 == -10) # place the max z point at z=-10

* and of course, you can mix and match operators

        component1.place(~component1 == +component2,
                         -component1 == ~component2,
                         +component1 == -component2)

# Transformations

* [`Chamfer([edge1, edge2, ...], chamfer_distance)`](https://jesusfreke.github.io/fscad/fscad.html#Chamfer)
* For an unequal chamfer:<br>
  [`Chamfer([edge1, edge2, ...], chamfer_distance, chamfer_distance2)`](https://jesusfreke.github.io/fscad/fscad.html#Chamfer)
* [`Fillet([edge1, edge2, ...], radius)`](https://jesusfreke.github.io/fscad/fscad.html#Fillet)
* [`Extrude(planar_entity, height)`](https://jesusfreke.github.io/fscad/fscad.html#Extrude)
* Extrudes planar_entity until it intersects with entity<br>
  [`ExtrudeTo(planar_entity, entity)`](https://jesusfreke.github.io/fscad/fscad.html#ExtrudeTo)
* [`Loft(planar_component1, planar_component2, ...)`](https://jesusfreke.github.io/fscad/fscad.html#Loft)
* Normally, you can use component.scale() for uniform scaling. This object allows for non-uniform scaling.<br>
  [`Scale(component, x, y, z)`](https://jesusfreke.github.io/fscad/fscad.html#Scale)
* Splits the faces of component where they intersection with splitting_tool<br>
  [`SplitFace(component, splitting_tool)`](https://jesusfreke.github.io/fscad/fscad.html#SplitFace)
* Allows the creation of threads on a cylindrical face<br>
  [`Threads(cylindrical_entity, thread_profile, pitch)`](https://jesusfreke.github.io/fscad/fscad.html#Threads)<br>
  thread_profile is specified as a list of 2d tuples. e.g. for a basic 45 degree triangular cross section with pitch 1:<br>
  `[(0, 0), (.5, .5), (0, 1)]`




