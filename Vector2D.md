Contains float for x and y cords as well as vector maths

Constructor : Vector2D(float x, float y)

SquareMagnitude()
Returns float unsquared magnitude

Magnitude()
Returns float magnitude

Normalized()
Returns normalized vector

Distance(Vector2D)
Returns distance between this vector and other

ReturnClosestPoint(std::vector<Vector2D>)
Compares this point to a point list to return the closest point

OrthoRight()
Return right orthogonal vector to this vector

OrthoLeft()
Return right orthogonal vector to this vector

Rotate(float radiant)
Rotates this vector according to radiant angle (Counter clock wise)

/*OPERATORS*/

Vector2D + Vector2D

Vector2D - Vector2D

- Vector2D

Vector2D += Vector2D

Vector2D -= Vector2D

Vector2D * float

Vector2D / float

Vector2D > Vector2D

Vector2D < Vector2D


/*GETTERS*/

X()
returns x

Y()
returns y

setX()
sets x

setY()
sets y

setValues(float x, float y)
sets both x and y

