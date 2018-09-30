Since Safe Units is typesafe, it must compute units at compile time. Due to some technical limitations of what you can do with types in TypeScript, there is one major limitation to this library: The exponents for dimensions of your units are limited to integers between -5 and 5 (inclusive). This means that you can not represent a value of 30 m<sup>6</sup> in this library (though, why would you?).

In the research I've conducted for this library I cannot find any instances in which it would be useful to use units with such extreme exponents. If you're aware of any such use cases, please [file an issue](https://github.com/jscheiny/safe-units/issues/new) to discuss it.

The result of this limitation is that certain operations may feel somewhat expectedly. With any luck, these should never occur in practice, but just in case, here's a list of what can fail:

## Multiplication / Division

If two units will multiply or divide together to create an exponent out of range a compile error will occur. This will fail at compile time by marking the argument as invalid.

```ts
const a = Measure.of(1, meters.cubed());
const b = Measure.of(1, meters.pow(-3));
const product = a.times(a); // Error, since the result would have unit m^6
//                      ~
const quotient = a.over(b); // Error, since the result would have unit m^-6
//                      ~
```

## Exponentiation

The `squared` and `cubed` methods of measure will fail when applied to measures that would create invalid results. This will fail at compile time because for measures which are cannot be squared or cubed these methods will have type `never`

```ts
const m = Measure.of(30, meters.cubed());
const a = m.squared(); // Error, squared has type never
//        ~~~~~~~~~~~
const b = m.cubed(); // Error, cubed has type never
//        ~~~~~~~~~
```

The pow method of measure will fail a little more subtly, by returning a value of type `never` when provided an exponent that is not allowed. 

```ts
const m = Measure.of(30, meters.squared()).pow(4);
const s = m.toString() // Error, m is of type never so this is not allowed
//          ~~~~~~~~ 
```

## Roots

Using `SafeMath` to take square and cube roots of measures will fail when those would result in fractional exponents (exponents must be integers). These will fail at compile time by marking the argument as invalid.

```ts
const value = Measure.of(30, meters);
SafeMath.sqrt(value); // Error, since the result would have unit m^(1/2)
//            ~~~~~
SafeMath.cbrt(value); // Error, since the result would have unit m^(1/3)
//            ~~~~~
