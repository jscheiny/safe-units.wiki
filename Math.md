Safe Units provides an object called `SafeMath` which provides many of the same functions as the built in JavaScript `Math` object except for usage on measures.

# Unit preserving functions

The following unary functions are provided that have no effect on the unit of the measure:

- `abs`
- `ceil`
- `floor`
- `fround`
- `round`
- `trunc`

Thef following functions operate on 1 or more arguments (note that at least one argument must be provided to infer what unit of the result should be):

- `hypot`
- `max`
- `min`
- `sum`

# Unit altering functions

The following functions will alter the unit of the result to match the operation performed:

- `sqrt`
- `cbrt`

# Trigonometric functions

Trig functions are provided which only operate on units of `PlaneAngle`, `Dimensionless`, and `Length`:

- `cos(x: PlaneAngle): Dimensionless`
- `sin(x: PlaneAngle): Dimensionless`
- `tan(x: PlaneAngle): Dimensionless`
- `acos(x: Dimensionless): PlaneAngle`
- `asin(x: Dimensionless): PlaneAngle`
- `atan(x: Dimensionless): PlaneAngle`
- `atan2(y: Length, x: Length): PlaneAngle`

# Arithmetic functions

Arithmetic functions are provided as convenience:

- `add`
- `subtract`
- `multiply`
- `divide`