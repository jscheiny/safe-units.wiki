The default Safe Units `Measure` class is specifically designed around using measures where the underlying values are represented by the JavaScript `number` type. However, it wouldn't be unreasonable to want measures where the values have different requirements. For example, one might want measures with arbitrary precision or measures on the rational numbers. Creating such a measure class can be accomplished by using the `createMeasureType` function.

## Example

Suppose we have a our own number type:

```ts
class WrappedNumber {
    constructor(public readonly value: number) {}
}

function wrap(value: number) {
    return new WrappedNumber(value);
}
```

Let's create a `WrappedMeasure` class that operates in the realm of wrapped numbers.

```ts
import { createMeasureType, GenericMeasure, Unit } from "safe-units";

type WrappedMeasure<U extends Unit> = GenericMeasure<U, WrappedNumber>;
const WrappedMeasure = createMeasureType({
    guard: (value: any): value is WrappedNumber => value instanceof WrappedNumber,
    one: () => wrap(1),
    neg: x => wrap(-x),
    add: (x, y) => wrap(x.value + y.value),
    sub: (x, y) => wrap(x.value - y.value),
    mult: (x, y) => wrap(x.value * y.value),
    div: (x, y) => wrap(x.value / y.value),
    pow: (x, y) => wrap(x.value ** y),
    lt: (x, y) => x.value < y.value,
    lte: (x, y) => x.value <= y.value,
    eq: (x, y) => x.value === y.value,
    neq: (x, y) => x.value !== y.value,
    gte: (x, y) => x.value >= y.value,
    gt: (x, y) => x.value > y.value,
    format: x => `${x}`,
});
```

