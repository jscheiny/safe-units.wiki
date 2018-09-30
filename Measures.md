The `Measure` class provides the core of the functionality of Safe Units. A `Measure` is a value associated with a unit (e.g. 5 meters, 10 seconds). A `Measure` may be given a symbol to indicate that it itself represent some unit (e.g. 0.3048 meters might be given the symbol "ft").

**Note:** The `Measure` class provides functionality for manipulating units with values represented by the JavaScript `number` type. For different numeric types see [Generic Measures](Generic-Measures).

## Construction

### `Measure.of`
```ts
Measure.of<U>(value: number, quantity: Measure<U>, symbol?: string): Measure<U>
```

Creates a measure that is a scalar multiple of a given measure. An optional symbol maybe provided to name the resulting measure. Examples:

```ts
const d1 = Measure.of(30, meters);
const feet = Measure.of(0.3048, meters, "ft");
const d2 = Measure.of(10, feet);
const minutes = Measure.of(60, seconds, "min");
```

### `Measure.dimensionless`

```ts
Measure.dimensionless(value: number): Measure<{}>
```

Creates a dimensionless measure value.

```ts
const scalar = Measure.dimensionless(2);
const distance = Measure.of(20, meters);
const doubled = distance.times(scalar); // 40 m
```

### `Measure.unsafeConstruct`

```ts
Measure.unsafeConstruct<U>(value: N, unit: UnitWithSymbols<U>, symbol?: string): Measure<U>;
```

Used to construct measures from raw units when more explicit unit manipulation is required, should be avoided when possible.

### `Measure.dimension`

```ts
Measure.dimension<Dim extends string>(dim: Dim, symbol?: string): Measure<{ [D in Dim]: 1 }>;
```

Constructs a dimension of a unit system along with a base unit for that dimension. For more information see [Defining Quantities](Defining-Quantities).

## Arithmetic

## Comparison



## Formatting