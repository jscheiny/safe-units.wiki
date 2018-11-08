The `Measure` class provides the core of the functionality of Safe Units. A `Measure` is a value associated with a unit (e.g. 5 meters, 10 seconds). A `Measure` may be given a symbol to indicate that it itself represent some unit (e.g. 0.3048 meters might be given the symbol "ft"). Measures are immutable and any operation on a measure returns a new measure.

**Note:** The `Measure` class provides functionality for manipulating units with values represented by the JavaScript `number` type. For different numeric types see [Generic Measures](Generic-Measures).

# Construction

## `Measure.of`
```ts
Measure.of<U>(value: number, quantity: Measure<U>, symbol?: string): Measure<U>
```

Creates a measure that is a scalar multiple of a given measure. An optional symbol maybe provided to name the resulting measure. 

*Examples:*

```ts
const d1 = Measure.of(30, meters);
const feet = Measure.of(0.3048, meters, "ft");
const d2 = Measure.of(10, feet);
const minutes = Measure.of(60, seconds, "min");
```

## `Measure.dimensionless`

```ts
Measure.dimensionless(value: number): Measure<{}>
```

Creates a dimensionless measure value.

*Examples:*

```ts
const scalar = Measure.dimensionless(2);
const distance = Measure.of(20, meters);
const doubled = distance.times(scalar); // 40 m
```

## `Measure.unsafeConstruct`

```ts
Measure.unsafeConstruct<U>(value: N, unit: UnitWithSymbols<U>, symbol?: string): Measure<U>;
```

Used to construct measures from raw units when more explicit unit manipulation is required, should be avoided when possible.

## `Measure.dimension`

```ts
Measure.dimension<Dim extends string>(dim: Dim, symbol?: string): Measure<...>
```

Constructs a dimension of a unit system along with a base unit for that dimension. For more information see [Defining Quantities](Defining-Quantities).

## `Measure.isMeasure`

```ts
Measure.isMeasure(value: any): value is Measure<any>
```

Since `Measure` isn't technically a class, you can't check that a value is a measure by using `instanceof`. Instead, use this method to determine if a given value is a `Measure`.

# Operations

## `negate`

```ts
Measure<U>.negate(): Measure<U>
```

Returns a new measure containing the negative value of the original.

*Examples:*

```ts
const pos = Measure.of(30, meters);
const neg = pos.negate(); // -30 m
```

## `plus` / `minus`

```ts
Measure<U>.plus(other: Measure<U>): Measure<U>
Measure<U>.minus(other: Measure<U>): Measure<U>
```

Adds or subtracts a value from the measure and returns a new measure with the result. Only measures of the same unit may be added or subtracted.

*Examples:*

```ts
const d1 = Measure.of(30, meters);
const d2 = Measure.of(10, meters);
const d3 = Measure.of(100, feet);
const t1 = Measure.of(2, minutes);

const sum = d1.plus(d2); // 40 m
const diff = d1.minus(d2); // 20 m

const good = d1.plus(d3); // Fine because both are lengths
const bad = d1.plus(t1); // ERROR
```

## `times` / `over` / `per`

```ts
Measure<U>.times<V>(other: Measure<V>): Measure<...>
Measure<U>.over<V>(other: Measure<V>): Measure<...>
Measure<U>.per<V>(other: Measure<V>): Measure<...>
```

Multiplies or divides two measures together and returns a new measure and result. Both `over` and `per` are aliases for division and do the same thing. The resulting unit is computed at compile time to be the result of multiplying or dividing those units together.

```ts
const dist = Measure.of(30, meters);
const time = Measure.of(10, seconds);

const product1 = dist.times(time); // 300 m*s
const quotient1 = dist.over(time); // 3 m/s

const mass = Measure.of(10, kilograms);
const acceleration = Measure.of(50, meters.per(seconds.squared()));

// Works! The result of mass times acceleration is force
const force: Force = mass.times(acceleration);

// ERROR: A measure of force cannot be assigned to a measure of pressure
const bad: Pressure = mass.times(acceleration);
```

**Note:** There are limitations on what measures you may multiply and divide. See [Limitations](Limitations).

## `scale`

```ts
Measure<U>.scale(value: number | Measure<{}>): Measure<U>
```

A convenience method for multiplying a measure by a dimensionless value.

```ts
const t = Measure.of(10, seconds);
const three = Measure.dimensionless(3);

const doubled = t.scale(2); // 20 s
const tripled = t.scale(three); // 30 s
```

## `inverse` / `reciprocal`

```ts
Measure<U>.inverse(): Measure<...>
Measure<U>.reciprocal(): Measure<...>
```

Computes the reciprocal of the value and unit of the measure. The methods are identical.

*Examples:*

```ts
const freq: Frequency = Measure.of(30, hertz); // 30 1/s

const cycle: Time = freq.inverse(); // 1/30 s
```

## `pow` / `squared` / `cubed`

```ts
Measure<U>.pow(exponent: Exponent): Measure<...>
Measure<U>.squared(): Measure<...>
Measure<U>.cubed(): Measure<...>
```

The first method, `pow` raises a measures value and unit to a given exponent (within a limited range). The last two methods, `squared` and `cubed` convenience methods for `measure.pow(2)` and `measure.pow(3)` respectively.

*Examples:*

```ts
const side = Measure.of(10, meters);

const area: Area = side.squared(); // 100 m^2
const volume: Volume = side.cubed(); // 1000 m^3

const s: Length = volume.pow(-3); // 10 m
```

**Note:** There are limitations on what measures you may exponentiate. See [Limitations](Limitations).

## Comparisons

```ts
Measure<U>.isLessThan(other: Measure<U>): boolean;
Measure<U>.isLessThanOrEqualTo(other: Measure<U>): boolean;
Measure<U>.isEqualTo(other: Measure<U>): boolean;
Measure<U>.isNotEqualTo(other: Measure<U>): boolean;
Measure<U>.isGreaterThanOrEqualTo(other: Measure<U>): boolean;
Measure<U>.isGreaterThan(other: Measure<U>): boolean;
```

Comparison methods between two measures. Measures are only comparable if they are of the same unit.

*Examples:*

```ts
const t1 = Measure.of(30, minutes);
const t2 = Measure.of(0.25, hours);
const d1 = Measure.of(10, meters);

t1.isGreaterThan(t2); // true and valid since both are times
t1.isEqualTo(d1) // ERROR
```

## Symbols / `withSymbol`

```ts
Measure<U>.withSymbol(symbol: String): Measure<U>;
```

Duplicates the current measure and gives it a symbol. Symbols are specific to an instance of a measure, performing operations on that measure will not pass along any symbols to the resulting measures. Calling `m.withSymbol(s)` is equivalent to calling `Measure.of(1, m, s)`. The symbol of a measure can be seen by accessing the readonly `symbol` field.

```ts
const squareMeters = meters.squared().withSymbol("sq. m");

console.log(squareMeters.symbol); // sq. m

// All of the following lose the symbol from squareMeters:
const r1 = squareMeters.scale(2);
const r2 = Measure.of(10, squareMeters);
const r3 = squareMeters.over(meters);
```

Symbols are used in the converting other measures into strings as can be seen below.

## Formatting

```ts
Measure<U>.toString(): string;
Measure<U>.in(unit: Measure<U>): string;
```

The first method, `toString`, creates a string version of the unit, ignoring any symbol information on that measure. The second method, `in`, will format a given unit as if its given in units of the second measure, assuming the second measure has a symbol. If not, this is equivalent to calling `toString()`.

*Examples:*

```ts
const kilometers = Measure.of(1000, meters, "km"); // Or: Measure.of(1000, meters).withSymbol("km")

const distance = Measure.of(5, kilometers);
console.log(distance.toString()); // 5000 m
console.log(distance.in(kilometers)); // 5 km

const force = Measure.of(30, newtons);
console.log(force.toString()); // 30 kg * m * s^-2
console.log(force.in(newtons)); // 30 N
```

## `unsafeMap`

```ts
Measure<U>.unsafeMap(fn: (value: number) => number): Measure<U>
```

Performs a mapping on the value of a measure without affecting the unit of the measure. This is for conveniently implementing certain mathematical functions on measures that don't change the unit. This should be avoided when possible.

*Examples:*

```ts
function abs<U extends Unit>(measure: Measure<U>) {
   return measure.unsafeMap(Math.abs);
}

const neg = Measure.of(-30, meters);
const pos = abs(neg); // 30 m
```

# Representation

A `Measure` represents a value in terms its most basic units. For example, consider we build up a unit system for currency as follows:

```ts
const dollars = Measure.dimension("currency", "$");
const Currency = dollars;
type Currency = typeof dollars;

const CashFlowRate = Currency.over(Time);
type CashFlowRate = typeof CashFlowRate;

const pounds: Currency = Measure.of(1.31, dollars, "£");
```

Then when deriving values from `pounds`, the underlying values are still represented as dollars:

```ts
const profit: Currency = Measure.of(60, pounds); // 78.6 dollars
const elapsed: Time = Measure.of(1, minutes);    // 60 seconds
const rate: CashFlowRate = profit.per(elapsed);  // 1.31 dollars / second
```

In this way, we never actually have to perform unit conversions since, under the hood, all measures with the same dimension are always represented with the same units. We can format these values using any unit we want with the `in` method:

```ts
const poundsPerSecond: CashFlowRate = pounds.per(seconds).withSymbol("£/s");

profit.in(pounds); // 60 £
elapsed.in(minutes); // 1 min
rate.in(poundsPerSecond); // 1 £/s
``` 