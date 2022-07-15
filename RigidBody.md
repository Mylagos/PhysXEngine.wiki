RigidBody is the core of the physical body, it does the calculus for the velocity of the object, adds forces, and so on and so forth.

MEMBERS

Vector2D
Position

std::vector<Vector2D>
Forces

Vector2D
Summforces

Vector2D
Velocity

float
Mass

bool
IsColliding

std::unique_ptr<collider>
ColliderPtr


CONSTRUCTORS

RigidBody()
Default constructor

RigidBody(Vector2D position, float mass)
Advanced default constructor

RigidBody(Vector2D position, float radius, float mass)
Constructor for circles

RigidBody(Vector2D position, Vector2D widthToHeight, float mass)
Constructor for rectangles

RigidBody(Vector2D position, Vector2D widthToHeight, float mass, float rotation);
Constructor for oriented rectangles


METHODS

Update(float deltatime)
Will use all below methods 

ApplyVelocity(float deltaTime)
Multiply velocity by deltatime to make even speed relative to frames per seconds

ApplyForce()
Velocity += forces

AddForce(Vector2D)
Emplaces force into forces list

SumForce()
Concatenate all forces together

ClearForces()
Clears summforce

