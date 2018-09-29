We define a **quantity** as the type of a measurement. This includes things like length, time, force, velocity, and pressure. Safe Units contains many built in quantities so we can write typesafe code simply:

```ts
import { Acceleration, Time, Velocity } from "safe-units";

function computeAcceleration(speed: Velocity, time: Time): Acceleration {
   return speed.over(time);
}
```

## Dimensions & Base Units

A **dimension** is the basis of a unit system. Units are composed of multiplying together multiple dimensions. For example, in the SI unit system we have the following dimensions, each corresponding to a base unit of the unit system

- Length - meters (m)
- Mass - kilograms (kg)
- Time - seconds (s)
- Electric Current - amperes (A)
- Temperature - kelvin (K)
- Amount of substance - moles (mol)
- Luminous intensity - candelas (cd)

We can use the `Measure.dimension` static method to define base units for a given dimension. Here's how Safe Units defines the dimensions and base units for length and time:

```ts
const meters = Measure.dimension("length", "m");
type Length = typeof meters;
const Length = meters;

const seconds = Measure.dimension("time", "s");
type Time = typeof seconds;
const Time = seconds;
```

Let's break this down:

First note that `Measure.dimension` takes two arguments. The first should be a unique string literal that defines the name of the dimension that we are creating. Note that if two calls to `Measure.dimension` are made with the same first argument, they will be considered the same dimension. The second argument is the symbol for the base unit of that dimension. This returns a `Measure` that represents 1 base unit (in the example above 1 meter and 1 second).

