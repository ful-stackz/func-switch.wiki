Welcome to the `func-switch` wiki!

## Contents

- [Getting started (@github pages)](https://ful-stackz.github.io/func-switch)
- [Concepts](#concepts)
  - [Returning values vs side-effects](#returning-values-vs-side-effects)
    - [Returning values](#returning-values)
    - [Side-effects](#side-effects)
  - [Conditions](#conditions)
    - [Value conditions](#value-conditions)
    - [Array conditions](#array-conditions)
    - [Evaluation functions](#evaluation-functions)
  - [Fallthrough](#fallthrough)

## Concepts

> **Note**
>
> Examples assume that the `func-switch` function is imported as `$switch`, eg.
>
> `import $switch from 'func-switch'`

### Returning values vs side-effects

Sometimes you want to be all functional and immutable, sometimes you just need to update the Vue/React/Svelte/etc. state. `func-switch` allows you to do both just as easily!

#### Returning values

> `.match(): T`
>
> where T is the type of the original value  
> **can only be chained to `.default()`**

Consider the following vanilla JavaScript example:

```javascript
const monthToString = (month) => {
  switch (month) {
    case 0:
      return 'January'
    case 1:
      return 'February'
    // ...
    default:
      return 'December'
}
```

The `monthToString` function takes a numeric value and returns the name of the month it represents (starting at `0`).

Essentially, when a case is matched a value is returned. To implement the same thing with `func-switch` you must follow the following rules.

1. Return a value from the callback of the matched case
2. Chain a `.default()` to the end of the switch tree; trees with no default condition **can't return a value**
3. Chain `.match()` to the end of the tree

```javascript
$switch(value)
  .when(0, () => 'January')
  .when(1, () => 'February')
  .default(() => 'December')
  .match()
```

#### Side-effects

When your goal is to simply cause a side-effect when a condition is matched then the `.default()` becomes optional and you can omit the `.match()` altogether.

```javascript
$switch(status)
  .when('ok', () => {
    // handle ok
  })
  .when('error', () => {
    // handle error
  })
```

### Conditions

> `.when(condition: T | T[] | (value: T) => boolean, callback: (value: T) => void): Switch<T>`

In `func-switch` conditions are chained to the main switch tree with the help of the `.when()` function. The original value can be matched against different types of conditions - value, array of values or an evaluating function.

#### Value conditions

> `.when(condition: T, callback: (value: T) => void): Switch<T>`
>
> where T is the type of the original value

This is the simplest and most common condition type. Evaluating whether the condition is a match is as simple as checking whether the original value and the condition value have the same type and value, eg. `originalValue === conditionValue`.

```javascript
$switch(position)
  .when(1, () => 'gold')
  .when(2, () => 'silver')
  .when(3, () => 'bronze')
  .default(() => 'no medal :(')
```

#### Array conditions

> `.when(condition: T[], callback: (value: T) => void): Switch<T>`
>
> where T is the type of the original type

An array of conditions allows you to define a number of conditions and if any of them matches the original value the callback for that case will be invoked. A synonym to an array of conditions would be `if (originalValue === condition1 || originalValue === condition2 || etc.)`

```javascript
$switch(position)
  .when(1, () => 'winner')
  .when([2, 3], () => 'top 3'
  .when([4, 5], () => 'top 5')
  .when([6, 7, 8, 9, 10], () => 'top 10')
  .default(() => 'thanks for playing')
```

#### Evaluation functions

> `.when(condition: (value: T) => boolean, callback: (value: T) => void): Switch<T>`
>
> where T is the type of the original value

An evaluation function allows you to have some dynamic logic for evaluating whether the callback of the case is a match for the original value.

```javascript
$switch(value)
  .when((val) => val.startsWith('#'), () => 'hex color')
  .when((val) => val.startsWith('rgba'), () => 'color with opacity')
  .when((val) => val.startsWith('rgba'), () => 'regular color')
  // etc.
```

### Fallthrough

> In `func-switch` the fallthrough is completely ignored.

The most basic usage of any `switch` would be to get a simple value as input, go over some conditions and execute the logic provided for each matched condition. In some languages, when using `switch` you get to use the `break` keyword and the so called _fallthrough_ effect, i.e.:

```javascript
// fallthrough
let result = ''
switch (value) {
  case 2:
    result += '2'
  case 4:
    result += '4'
  case 6:
    result += '6'
}
// value = 2 => result = '246'
// value = 4 => result = '46'
// value = 6 => result = '6

// not fallingthrough
let result = ''
switch (value) {
  case 2:
    result += '2'
    break

  case 4:
    result += '4'
    break

  case 6:
    result += '6'
    break
}
// value = 2 => result = '2'
// value = 4 => result = '4'
// value = 6 => result = '6'
```

In `func-switch` the fallthrough is completely ignored. If one condition evaluates to true then the callback of that condition will be executed and the remaining conditions will be ignored.

```javascript
const result = $switch(true)
  .when(true, () => 'first matched condition')
  .when(true, () => 'second matched condition?')
  .when(() => true, () => 'third condition?')
  .when([true], () => 'oh come on')
  .default(() => 'default')
  .match()
// result === 'first matched condition'
```