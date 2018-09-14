
Goals
- consistent clean API for users
  - function based API, not object
  - consistent parameters; options followed by objects
  - functions operate on multiple objects, not single objects, i.e. function (...params)
- declarative design structures
  - users can assemble structures via API calls, or direct declarations
- performance improvements
  - use arrays for all internal objects, not object attributes
  - caching of structures
  - align objects to WebGL structures

## 2D Shapes and Geometry

Major Issues:
- need complete set of 2D shapes (API)
- need complete set of 2D geometry
- need to rework path to be descriptive

Major questions:
- should all shapes be declared as Path structures? Readable? Useable?
- what is the separation between API and GEOMETRY?

### 2D API (Declarative)

line
- point, point

triangle
- ??

rectangle
- center
- radius X Y

arc (alias of ellipsis?)
- center
- radius R ??
- start angle
- end angle
- segments

ellipsis
- center
- radius X Y
- start angle
- end angle
- segments

polygon
- array of points

### 2D API (Aliases)

square ==> rectangle
- radius R ==> radius R R

circle ==> ellipsis
- radius R ==> radius: R R

### 2D Geometry 

Ray

Line

Polygon

## The SVG 2 basic shapes....

Mathematically, these shape elements are equivalent to a ‘path’ element that would construct the same shape. The basic shapes may be stroked, filled and used as clip paths.

- 10.2. The ‘rect’ element
- 10.3. The ‘circle’ element  // WHY?
- 10.4. The ‘ellipse’ element
- 10.5. The ‘line’ element
- 10.6. The ‘polyline’ element
- 10.7. The ‘polygon’ element

Path  (relative and absolute points)
  - moveto x y
  - lineto x y
  - cubic Bézier 2 control points, end point
  - quadratic Bezier
  - arc radius rx ry rotation large sweep

SVG parameters...
- cx cy
- rx ry

## DXF 2D Entities
- ARC
- CIRCLE
- ELLIPSE
- HATCH
- HELIX
- LINE
- LWPOLYLINE
- MLINE
- POLYLINE
- RAY
- SUN

## Paths

### Currently:

Class ‘path2’
- api at odds with the rest ie const path = new Path2() path = path.appendArc(xxxx)
- points are calculated, and added to data structure

### Future

descriptive : data describes each path segment/ curve that makes up a complex 2D shape
seperation of concerns : data vs internal representation
we describe : [point1, point2, handle1, handle2]

path()
- line : start, end
- arc : start, center, radius, startAngle, endAngle
- quadratic bezier: start, controlPoint1, controlPoint2
- cubic bezier: start, , controlPoint1, controlPoint2, end

Questions...
- how to represent in declarative form?
- is support for relative and absolute points required?
- is close required? Or computed?

