# Shapes in Construct

So far you've seen the basics of how to define and use constructions. However, these features do not allow us to construct everything we might want. Notably, they don't allow us to talk about anything other than points, lines, circles, segments, and rays... What if we want to talk about triangles?

The answer to this is another feature of Construct: *shapes*. In fact, you've seen shapes already, you just didn't know it. The built-in "constructions" `line`, `circle`, `segment`, and `ray` are more than constructions -- they're shapes!

What's the difference? In some ways they're similar, in fact the key similarity is that every shape has a construction (by the same name) that creates it. That's why you can write `let C = circle(A, B)`.

## Shapes are Types

There are differences though, properties that shapes have that constructions do not. First, shapes are new *types* of objects -- and as such they can be given to other constructions. For example, we can define `intersect_two_lines`:

```
construction intersect_two_lines
given line l, line p
let I = intersection(l, p)
return I
```

and then place 4 points and use it

```
>> :reset
>> let l1 = line(A, B)
>> let l2 = line(C, D)
>> let I = intersect_two_lines(l1, l2)
```

## Defining Shapes

Shapes are also defined *slightly* differently than constructions. Shape definitions *cannot* be done in the shell, and they look like this:

```
shape triangle
given point A, point B, point C
let s1 = segment(A, B)
let s2 = segment(B, C)
let s3 = segment(C, A)
return s1, s2, s3
```
the list returned at the end is the set of points that make up the shape -- in this case the boundary of the triangle. If the shape is intersected with another object, this is the set of points that will be intersect with that object.

## Deconstructing Shapes

The other key difference is that once a shape is constructed, it can also be *deconstructed*, recovering the original objects that were used to create it. The following construction leverages that:

```
construction perpendicular_bisector_of_segment
given segment s
let segment(A, B) = s
let p = perpendicular_bisector(A, B)
return p
```

Built-in shapes are not the only shapes that can be deconstructed: *any* shape can! Consider the following example:

```
construction orthocenter
given triangle t
let triangle(A, B, C) = t
let p = perpendicular_bisector(A, B)
let l = perpendicular_bisector(A, C)
let O = intersection(p, l)
return O
```

this construction uses the corners of the triangle to find that triangle's orthocenter.
