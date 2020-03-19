# Computer Graphics Maths
## Matrices.

### Elements : 

- Matrix
- Square matrices
- Coefficient (entry, element)
- Access operator/ Accessor

### Operations : 

- translate
- scale
- rotate
- Matrix product

***

### Definitions :

**Matrix :**
A matrix is a way of combining all the transformations (scale, rotation, translation) into one single structure. Multiplying a point or a vector by this structure (the matrix) gives us a transformed point or vector.

```
Matrix4f M(…); //set the matrix for translation, rotation, scale
Vec3f P = Vec3f(1, 1, 1);
Vec3f Ptransformed = P * M; // do everything at once, translate, rotate, scale
```

Matrices often appear as two-dimensional array of numbers. To define a two-dimensional array of numbers we use the standard notation m x n where m and n are two numbers that represent the size of this array. M and n respectively represent the number of rows and columns of the matrix. Here is an example of a a [3x5] matrix : 

```
⎡ 1  3  7  9  0 ⎤
⎢ 3  3  0  8  3 ⎥
⎣ 9  1  0  0  1 ⎦
```


The numbers of the matrix are the matrix coefficients (you might come across the term entry or element but coefficient is often used in CG) and we usually use the subscripts I, j to point a particular coefficient in the matrix. Matrices themselves are most of the time written with capital letters (M, A, B, etc).

Mij where i is the row and j is the column.

In CG we are mostly using matrices which are said to be squared, that is where m and n are equal. Typically in CG, we will be interested in 3x3 or 4x4 matrices.
Example (template mechanism is used in case we need float or double precision) : 

```
template<typename T>
class Matrix44
{
Public:
	Matrix44() {}
	const T* operator [] (uint8_t I) const { return (m[I]); }
	T* operator [] (uint8_t I) { return (m[I]); }
	// initialise the coefficients of the matrix with the coefficients of the identity matrix
	T m[4][4] = {{1, 0, 0, 0}, {0, 1, 0, 0}, {0, 0, 1, 0}, {0, 0, 0, 1}};
};

Typedef Matrix44<float> Matrix44f;
```

> WARNING : C++ advice only
These operators in the Matrix44 class:
```
const T* operator [] (uint8_t I) const { return (m[I]); }
T* operator [] (uint8_t I) { return (m[I]); }
```

Are sometimes called access operator or accessor. They are used to access the coefficients of the matrix without having to access explicitly the member variable m[4][4]. Typically, you would access the coefficients that way :

```
Matrix44f mat;
Mat.m[0][3] = 1.f;
```

But with the access operators, you can write:
```
Matrix44f mat;
mat[0][3] = 1.f;
```

**Operation implementations :**

_Matrix product :_
Matrices can be multiplied with each other, and this operation is at the heart of the point or vector-matrix transformation process. The result of a matrix multiplication (the technical term is matrix product, the product of two matrices) is another matrix:

M3 = M1 x M2
A matrix defines a concise way, a combination of linear transformations that can be applied to points and vectors. A matrix multiplication is a way of combining in one matrix the effect of two other matrices. In other words, the transformation that each matrix M1 and M2 would operate on a point or a vector can be combined in one sigle matrix M3.
An important rule is that two matrices M1 and M2 can only be multiplied if the number of columns in M1 is equal to the number of rows in M2. In other words if two matrices can be written as m x p and p x n they can be multiplied and it will give a matrix of size m x n. Two matrix p x m and n x p can not be multiplied because m and n are not equal. A 4x2 and 2x3 matrices can be multiplied and will give a 4x3 matrix. The multiplication of two 4x4 matrices gives a 4x4 matrix.

[M × P] x [P × N] = [M × N]

A matrix multiplication is a mathematical operation on the coefficients of the two input matrices. Notation wise, we use the subscripts i and j to denote these row and column indices. So imagine that we want to find out what’s the value of the coefficient Mi,j in the matrix M3. Let’s say that i=1 and j=2 (note that index 0 indicates either the first row or the first column of the matrix. Index 3 indicates the last row or column. Arrays start at index 0). To compute M3(1,2) we select all the coefficients of the second row in M1 (where M1 is a 4x4 matrix) and all the coefficients of the third column in M2 (where M2 is also a 4x4 matrix). That gives us two sequences of four numbers that we will multiply with each other and sum up in the following way:

```
	⎡ c00  c01  c02  c03 ⎤		⎡ c00  c01  c02  c03 ⎤
M1=	⎢ c10  c11  c12  c13 ⎥	M2=	⎢ c10  c11  c12  c13 ⎥
	⎢ c20  c21  c22  c23 ⎥		⎢ c20  c21  c22  c23 ⎥
	⎣ c30  c31  c32  c33 ⎦		⎣ c30  c31  c32  c33 ⎦

	M110 x M202+
M312=	M111 x M212+
	M112 x M222+
	M113 x M232

	M1i0 x M20j+
M3ij=	M1i1 x M21j+
	M1i2 x M22j+
	M1i3 x M23j
```

Here is the function that can be used to multiply two matrices together:

```
Matrix44 multiply(const Matrix44& m, const Matrix44& rhs) const
{
	Matrix44 mult;
	uint8_t i;
	uint8_t j;
	i = 0;
	while (i < 4)
	{
		j = 0;
		while (j < 4)
		{
			mult.m[i][j] = 	m.m[I][0] * rhs[0][j] +
					m.m[I][1] * rhs[1][j] +
					m.m[I][2] * rhs[2][j] +
					m.m[I][3] * rhs[3][j];
			j++;
		}
		i++;
	}
	return (mult);
}
```

Matrix multiplication is not commutative, M1 x M2 doesn’t give the same result as M2 x M1.

Source : scratchapixel.com
