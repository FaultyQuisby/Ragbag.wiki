# Computer Graphics Maths
## Points vectors and normals.

> "Geometry, is a branch of mathematics concerned with questions of shape, size, relative position of figures, and the properties of space." 

### Elements :

- Points
- Vectors
- Normals
- Coordinate Systems
- Matrices

### Operations :

- Transformations
- Trigonometric functions
- Matrix operations

***

### Definitions :

**Linear algebra :** Linear algebra is a branch of mathematics that has to do with the study of vectors.

**Vector :** Can be represented as an array of numbers, which can assume any desired length, also sometimes called a tuple (n-tuple). I means a direction (and some correponding magnitude, or size) in three-dimensional space.
possible notation : V=(a, b, c, d, e, f) where (a, b, c, d, e, f) are real numbers.

**Vector length :** When it is equal to 1 the vector is normalised.

**Normalised vector :** The act of normalising a vector involves altering the vector such that its length becomes 1, but its direction remains unchanged. Most of the time, we will want our vectors to be normalised (except when the length is meaningful eg. When we need to do operation on the distance between to points).

**Point :** A point is a portion in a three-dimensional space. Also represented by the aforementioned tuple notation.
possible notation : P=(x, y, z) where (x, y, z) are real numbers.

**Homogeneous point :** Sometimes it is necessary to add a fourth element for mathematical convenience.
Ph=(x, y, z, w)  
They are used when it comes to multiplying points with matrices.

**Normals :** A normal is the technical term used in CG (and Geometry) to describe the orientation of a surface of a geometric object at a point on that surface. The surface normal to a surface at point P can be seen as the vector perpendicular to a plane tangent to the surface at P. Normals are like vectors except that they do not transform the same way.

***

### Example of class defining Vectors, Points and Normals (Vec3) :

```template<typename T>
class Vec3
{
public:
	// 3 most basic ways of initialising a vector
	Vec3() : x(T(0)), y(T(0)), z(T(0)) {}
	Vec3(const T &xx) : x(xx), y(xx), z(xx) {}
	Vec3(T xx, T yy, T zz) : x(xx), y(yy), z(zz) {}
	T x, y, z;
};

typedef Vec3<float> Vec3f;

Vec3<float> a;
Vec3f b;
```

***

### Linear transformations :

**Translation :** Is a linear transformation of the original point. Applied to a vector it has no meaning, because where the vector begins (where it is centered) is not important, all « arrows » of the same length, pointing in the same direction are equivalent.

**Rotation :** (TBD).

***

### Notation : 

P→Translate→PT,
V→Rotate→VT,
The subscripted letter T stands for « transformed ».

Source : scratchapixel.com