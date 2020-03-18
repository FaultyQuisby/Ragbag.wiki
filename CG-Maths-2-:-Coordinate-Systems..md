# Computer Graphics Maths
## Coordinate systems.

### Elements : 

- Cartesian coordinate system
- Euclidian space
- Basis
- Ordered pair
- Left-Handed/Right-Handed coordinate system
- World coordinate system

### Operations : 

- Translation
- Scale
- Change of basis/Change of coordinate system

### Definitions :

**Cartesian coordinate system :** Two or more perpendicular infinite graduated axes that are de facto on the same plane/box.

**Ordered pair :** Two numbers separated by a coma, defining the coordinates (horizontal x, vertical y) of a point.

**Origin :** The point where the two axes cross, defined as 0.

**Translation :** A translation is adding some values the the point coordinates, it makes the point move.

**Scale :** A scale is a multiplication of the point’s coordinates by some value, it also makes it move.

**Change of basis :** A translation of the coordinate system as a whole.

**Euclidian space :** The infinite « box » including the three axes of a 3D Cartesian coordinate system.

**Basis :** The two or three axes.

**The world coordinate system :** In most 3D applications, each different type of coordinate system is defined with respect to a master coordinate system called the « world coordinate system ».

### Left-Handed/Right-Handed coordinate system :

Thumb is the « up vector ».
Index finger is the « forward vector ».
Middle finger is the « right vector ».

**Left-Handed** is when your left index is pointing forward, your left middle finger is pointing to your right and your thumb is pointing up.

**Right-Handed** is when your right index is pointing towards you, your right middle finger is pointing to your right and your thumb is pointing up.
The only thing that defines the handedness of the coordinate system is the orientation of the left (or right) vector relative to the up and forward vectors, regardless of what these axes represent.

**Warning !** 

The naming convention of the axes/fingers is free of choice. The thumb could be Y or Z or even X. Though the most popular convention used in CG defines the up vector as being the y-axis.

Source : scratchapixel.com