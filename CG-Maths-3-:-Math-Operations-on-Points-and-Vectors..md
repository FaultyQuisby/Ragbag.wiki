# Computer Graphics Maths
## Math Operations on Points and Vectors.

> WARNING : Cpp can use operator overloading, C cannot !

### Elements : 

- Vector class
- Point
- Norm/Magnitude
- Scalar Projection
- Pseudo vector
- Inward-pointing normal
- Outward-pointing normal

### Operations : 

- get a vector’s length
- normalize a vector
- dot product/scalar product of two vectors
- cross product of two vectors
- vector/point addition and subtraction

***

### Definitions :

**Vector class :**

```Template<typename T>
Class Vec3
{
Public:
	// 3 most basic ways of initializing a vector
	vec3() : x(T(0)), y(T(0)), z(T(0)) {}
	vec3(const T &xx) : x(xx), y(xx), z(xx) {}
	vec3(T xx, T yy, T zz) : x(xx), y(yy), z(zz) {}
	T x, y, z;
};
```

***

**Operation implementations :**

_Vector length :_
A vector can be seen as an array starting from one point and finishing to another. The vector itself indicates not only the direction of point B from A but also can be used to find out the distance (norm/magnitude) between A and B.
This is given by the length of a vector which can be easily computed with the following formula :
||V||=sqrt(V.x∗V.x + V.y∗V.y + V.z∗V.z)
In maths, the double bar (||V||) notation indicates the length of a vector (norm/magnitude).

```
T length(const Vec3<t> &v)
{
	return (sqrt(v.x * v.x + v.y * v.y + v.z * v.z));
}
```

_Vector normalisation :_
A normalised vector, is a vector whose length is 1. Such vector is also called a unit vector. The mathematical operation is the following :
V^ = V / ||V||
Note that the C++ implementation can be optimised. First we only normalise the vector if its length is greater than 0 (as dividing by 0 is forbidden). We then compute a temporary variable which is the invert of the vector length, and multiply each coordinate of the vector with this value rather than dividing them with the vector length. Multiplications are less costly than division in a program.
Euclidian norm implementation :

```
Void normalize(Vec3<T> &v)
{
	T len2 = v.x * v.x + v.y * v.y + v.z * v.z;
	if (len2 > 0)
	{
		T invLen = 1 / sqrt(len2);
		x *= invLen;
		y *= invLen;
		z *= invLen;
	}
}
```

_Dot product/Scalar product :_
The dot product or scalar product requires two vectors A and B and can be seen as the projection of one vector onto the other.
The result of a dot product is a real number (a float or double in programming). A dot product between two vectors is denoted with the dot sign :
A⋅B (It can also be sometimes written as <A,B>)
The dot product consists of multiplying each element of the A vector with its counterpart from vector B and taking the sum of each product. For 3D :
A⋅B=A.x∗B.x + A.y∗B.y + A.z∗B.z
Note that this is quite similar to the way we compute the length (distance) of a vector. If we take the square root of the dot product between two vectors that are equal (A = B), then what we get is the length of the vector. Thus we can write :
||V||2=V⋅V

```
T dot(const Vec3<T> &a, const Vec3<T> &b)
{
	return (a.x * b.x + a.y * b.y + a.z * b.z);
}
```

The dot product of two vectors relates to the cosine of the angle between the two vectors. If the two vectors A and B have unit length then the result of the dot product is the cosine of the angle subtended by the two vectors. 
If B is a unit vector then the product A⋅B gives ||A||cos(θ), The magnitude of the projection of A in the direction of B, with a minus sign if the direction is opposite. This is called the scalar projection of A onto B.
When neither A nor B is a unit vector, we can write that (A⋅B)/||B||
When the two vectors are normalised then taking the arc cosine of the dot product gives you the angle θ
Between the two vectors : θ=acos(A⋅B/||A||||B||) or θ=acos(A^ ⋅B^)
The dot product is a very important operation in 3D. It can be used for many things. As a test of orthogonality. When two vectors are perpendicular to each other, the result of the dot product between these two vectors is 0. When the two vectors are pointing in opposite directions, the dot product returns -1. When they are pointing the exact same direction, it returns 1. It is also used intensively	to find out the angle between two vector and the axis of a coordinate system (which is useful when the coordinates of a vector are converted to spherical coordinates).


_Cross product :_
The cross product is also an operation on two vectors, but to the difference of the dot product which returns a number, the cross product returns a vector. The particularity of this operation is that the vector resulting from the cross product is perpendicular to the other two. The cross product operation is written using the  following syntax :
C=A×B
To compute the cross product we will need to implement the following formula :
CX = AY∗BZ − AZ∗BY
CY = AZ∗BX − AX∗BZ
CZ = AX∗BY − AY∗BX
The vectors A and B define a plane and the resulting vector C is perpendicular to that plane.This is particularly useful to create coordinate systems.

```
template<typename T>
Vec3<T> cross(const Vec3<T> &a, const Vec3<T> &b)
{
	return Vec3<T>(
		a.y * b.z - a.z * b.y,
		a.z * b.x - a.x * b.z,
		a.x * b.y - a.y * b.x);
}
```

The cross product is anti-commutative (swapping the position of any two arguments negates the result) : if AxB=C then BxA=-C
When you compute a cross product between vectors you will always get the same unique solution. For instance if A = (1, 0, 0) and B = (0, 1, 0), C can only be (0, 0, 1). You should care about the handedness of the coordinate system because if the result of the computation is always the same, the way you will draw the resulting vector however, depends on the handedness of your coordinate system. In the case of a right-hand coordinate system, if you align the index finger along the A vector (for example the tangent at a point on the surface) and the middle finger along the B vector (the bitangent if you try to figure out the orientation of a normal), the thumb will point in the direction of the C vector (the normal).

In mathematics, the result of a cross product is called a **pseudo vector**. The order of the vector in the cross product operation is important when surface normals are computed from the tangent and bitangent at the point where the normal is computed. Depending on this order, the resulting normal can either be pointing towards the interior of the surface (**inward-pointing normal**) or away from it (**outward-pointing normal**).

_Addition and subtraction :_
Other mathematical operations on points are usually straightforward. A multiplication of a vector by a scalar or another vector gives a point. We can add two vectors to each other, subtract then, divide them, etc. Note that some 3D APIs make the distinction between points, normals and vectors. Technically they are subtle differences between each of them which can justify to create three separate classes/structs. 
For example: normals are not transformed like points and vectors, subtracting two points technically gives a vector, adding a vector to another vector or a point gives a point, etc.

```
template<typename T>
Class Vec3
{
Public:
	…
	Vec3<T> add (const Vec3<T> &v1, const Vec3<T> &v2) const
	{ return (Vec3<T>(v1.x + v2.x, v1.y + v2.y, v1.z + v2.z)); }
	Vec3<T> subtract(const Vec3<T> &v1, const Vec3<T> &v2) const
	{ return (Vec3<T>(v1.x - v2.x, v1.y - v2.y, v1.z - v2.z)); }
	Vec3<t> multiply(const Vec3<T> &v, const T &r) const
	{ return Vec3<T>(v.x * r, v.y * r, v.z * r)); }
};
```

Source : scratchapixel.com
