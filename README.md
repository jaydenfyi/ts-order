# 🔢 ts-order

A [fast](BENCHMARKS.md), type-safe sorting utility for JavaScript/TypeScript that gives you **declarative**, **composable**, and **immutable** multi-key ordering logic.

[API](#api) · [Compiled orders](#compiled-orders) · [Comparators](#ts-ordercomparator) · [Pattern matching](#ts-ordermatch) · [Benchmarks](BENCHMARKS.md)

## Installation

```bash
npm install ts-order
```

`ts-order` is ESM-only and requires Node.js 20 or later. The core package has no runtime dependencies.

## Quickstart

```ts
import { Order } from 'ts-order';

interface User {
	id: number;
	isActive: boolean;
	firstName: string;
	lastName: string;
	age: number | null;
	createdAt: Date;
	status: string;
}

const users: User[] = [/* ... */];

const byActiveAndName = new Order<User>()
	.by((u) => u.isActive, 'desc')
	.by((u) => u.lastName)
	.by((u) => u.firstName)
	.by((u) => u.id);

const sorted = byActiveAndName.sort(users);
```

Active users come first. Each subsequent key breaks ties. If all keys tie, items keep their input order. `sort()` returns a new array and leaves `users` unchanged.

## Sorting rules

These rules apply to `Order` and the `by` comparator builder:

- Keys sort in ascending order by default. Use `'desc'` to reverse a key without moving nulls or changing which group comes first.
- `null`, `undefined`, `NaN` and invalid dates tie and sort last in either direction. Use `nulls: 'first'` to put them first.
- The default comparison uses `<` and `>`. Use one type per key: strings, numbers, bigints, booleans (`false` before `true`), dates, or objects whose `valueOf()` returns a number or bigint.
- A custom `compare` receives nulls unchanged unless you set `nulls`. A `NaN` result counts as a tie.

## API

### `Order<T>`

Each builder method returns a new order. Start with `new Order<T>()` or `Order.by(...)`. To combine existing orders, pass them in priority order: `new Order([byName, byAge])`.

You can also call `Order.map(outer, subOrder)`, `Order.when(predicate, subOrder)`, `Order.reverse(order)` and `Order.sort(array, order)`.

#### `by(selector, options?)`

```ts
by<K>(selector: (value: T) => K, options: KeyOptions<K, T> & { compare: Comparator<K> }): Order<T>
by<K extends Comparable>(selector: (value: T) => K, options?: Direction | KeyOptions<K, T>): Order<T>
```

Adds a sort key. Pass `'desc'` as shorthand for `{ direction: 'desc' }`. For keys outside [the default comparison types](#sorting-rules), supply `compare`.

| Option      | Default     | Behavior                                                                                                |
| ----------- | ----------- | ------------------------------------------------------------------------------------------------------- |
| `direction` | `'asc'`     | `'desc'` reverses the step.                                                                             |
| `compare`   | `<` and `>` | Custom ascending comparator for the key. `direction` flips its result.                                  |
| `nulls`     | `'last'`    | Where [nulls](#sorting-rules) go in both directions.                                                    |
| `predicate` | none        | Items that pass sort first by this key. Items that fail come after, and later steps decide their order. |

```ts
const collator = new Intl.Collator('en');

const byNameAndAge = new Order<User>()
	.by((u) => u.lastName, { direction: 'desc', compare: collator.compare })
	.by((u) => u.age, { nulls: 'first' });

type Address = { city: string; postcode: string };
type Customer = { id: number; address: Address };
const byCity = Order.by((c: Customer) => c.address, {
	compare: (a, b) => a.city.localeCompare(b.city),
});

// Sort active users by age. For inactive users, skip age and sort by name.
const byAgeThenName = new Order<User>()
	.by((u) => u.age, { predicate: (u) => u.isActive })
	.by((u) => u.lastName);
```

#### `reverse()`

```ts
reverse(): Order<T>
```

Reverses each sort direction. Nulls and predicate matches keep their position.

```ts
const newestFirst = Order.by((u: User) => u.createdAt)
	.reverse();
```

#### `map(outer, subOrder)`

```ts
map<K>(outer: (value: T) => K, subOrder: Order<K>): Order<T>
```

Reuse an order for a nested value. Here, customer IDs break ties between matching addresses.

```ts
const byAddress = Order.by((a: Address) => a.city)
	.by((a) => a.postcode);

const byAddressThenId = new Order<Customer>()
	.map((c) => c.address, byAddress)
	.by((c) => c.id);
```

#### `when(predicate, subOrder)`

```ts
when(predicate: (value: T) => boolean, subOrder: Order<T>): Order<T>
```

Items that pass `predicate` come first. Use `subOrder` to sort them. The remaining items skip `subOrder`.

```ts
// Active users by last name and first name, then inactive users by ID.
const activeFirst = new Order<User>()
	.when(
		(u) => u.isActive,
		Order.by((u: User) => u.lastName).by((u) => u.firstName),
	)
	.by((u) => u.id);
```

#### `compare`

```ts
get compare(): (a: T, b: T) => number
```

Use `array.sort(order.compare)` to sort in place or `array.toSorted(order.compare)` to get a new array.

#### `sort(array)`

```ts
sort<U extends T>(array: readonly U[]): U[]
```

Returns a new array without changing the input. Use `order.sort(array)` for expensive keys. It calls each selector at most once per item. With `array.sort(order.compare)`, selectors can run many times per item.

<details>
<summary>Reusing an order across types</summary>

`Order<T>` is invariant in `T`, so `Order<{ name: string }>` does not match `Order<Staff>`. Wrap reusable orders in a generic function, or use an identity `map((x) => x, byName)`:

```ts
type Staff = { name: string; team: string; isActive: boolean };

const byName = <T extends { name: string }>() => Order.by((x: T) => x.name);

const activeByName = Order.by((s: Staff) => s.team)
	.when((s) => s.isActive, byName());
```

</details>

## Compiled orders

### `compile(order)`

```ts
function compile<T>(order: Order<T>): Order<T>;
```

For repeated sorts, compile the finished order once and reuse it. Adding a step returns an uncompiled order.

```ts
import { compile, Order } from 'ts-order';

const byStatusThenNewest = compile(
	Order.by((u: User) => u.status)
		.by((u) => u.createdAt, 'desc'),
);

const sorted = byStatusThenNewest.sort(users);
```

<details>
<summary>What the generated code looks like</summary>

A plain order loops over its steps and reads each step's options on every comparison:

```js
(a, b) => {
	for (const step of steps) {
		// (predicate check, when the step has one)
		const r = compareKeys(step, step.key(a), step.key(b)); // reads step.direction, step.nulls, step.compare
		if (r) return r;
	}
	return 0;
};
```

`compile()` unrolls those steps into straight-line code. For `byStatusThenNewest`, the generated `compare` matches this (formatted and renamed):

```js
// statusKey and createdAtKey are your two selectors, passed in as functions.
// isMissing tests for null, undefined, NaN and invalid dates.
function compare(a, b) {
	let x;
	let y;
	let missing;

	// Step 1: status, ascending, nulls last
	x = statusKey(a);
	y = statusKey(b);
	if (x !== y) {
		if (x !== null && y !== null) {
			if (x < y) return -1;
			if (x > y) return 1;
		}
		missing = isMissing(x);
		if (missing !== isMissing(y)) return missing ? 1 : -1;
	}

	// Step 2: createdAt, descending: the signs are swapped in the code
	x = createdAtKey(a);
	y = createdAtKey(b);
	if (x !== y) {
		if (x !== null && y !== null) {
			if (x < y) return 1;
			if (x > y) return -1;
		}
		missing = isMissing(x);
		if (missing !== isMissing(y)) return missing ? 1 : -1;
	}

	return 0;
}
```

Each direction and `nulls` setting becomes a constant, and unused predicates or custom comparators emit no code. Generated `sort` runs the same checks on keys computed once per item.

</details>

### `import 'ts-order/compile'`

To compile all orders on first use, add this import to your application entry point:

```ts
import 'ts-order/compile';
```

Avoid this import in libraries. It affects all orders from the same copy of `ts-order`, including existing orders. It does not affect `ts-order/comparator`.

If your environment blocks dynamic code generation (`new Function`), both forms fall back to standard sorting.

## `ts-order/comparator`

Use these functions with `Array.prototype.sort`, `toSorted`, or the `compare` option of a sort step.

### Comparators

| Export                    | Signature                                                      | Behavior                                                         |
| ------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------- |
| `compare`, `string`       | `<T extends Comparable>(a: T, b: T) => number`                 | Default `<` / `>` comparison. [Nulls](#sorting-rules) sort last. |
| `number`                  | `(a: number, b: number) => number`                             | Numeric ascending. `NaN` sorts last.                             |
| `boolean`                 | `(a: boolean, b: boolean) => number`                           | `false` before `true`.                                           |
| `date`                    | `(a: Date, b: Date) => number`                                 | Chronological ascending. Invalid dates sort last.                |
| `localeString`            | `(a: string, b: string) => number`                             | `String.prototype.localeCompare` with the default locale.        |
| `nullsFirst`, `nullsLast` | `<T>(fn: Comparator<T>) => Comparator<T \| null \| undefined>` | Moves `null` and `undefined` first or last. Does not move `NaN`. |
| `nansFirst`, `nansLast`   | `<T>(fn: Comparator<T>) => Comparator<T>`                      | Moves `NaN` first or last.                                       |

```ts
import { compare, nansLast, nullsLast, number } from 'ts-order/comparator';

[2, null, 1].sort(compare); // [1, 2, null]
[2, null, 1].sort(nullsLast(number)); // [1, 2, null]
[Number.NaN, 2, 1].sort(nansLast(number)); // [1, 2, NaN]
```

For locale-specific options, reuse an `Intl.Collator`:

```ts
const files = ['file10', 'file2', 'file1'];
const collator = new Intl.Collator('en', { numeric: true });
files.sort(collator.compare); // ['file1', 'file2', 'file10']
```

### Builders

Build a `Comparator<T>` without creating an `Order`:

- `by(key, options?)`: compares by a key selector, with the same options, `'asc'`/`'desc'` shorthand and rules as [`Order.by`](#byselector-options).
- `order(...comparators)`: chains comparators from most to least significant.
- `map(mapper, comparator?)`: maps each value, then compares with `comparator` (defaults to `compare`).
- `reverse(compareFn)`: flips a comparator's direction.
- `when(predicate, comparator)`: puts passing values first (sorted by `comparator`). Failing values tie for later comparators.

```ts
import { by, number, order, when } from 'ts-order/comparator';

const byName = order(
	by((u: User) => u.lastName),
	by((u: User) => u.firstName),
);

const evenFirst = order<number>(
	when((n) => n % 2 === 0, number),
	number,
);
[3, 2, 1, 4].sort(evenFirst); // [2, 4, 1, 3]
```

### Constants

`A_BEFORE_B` (`-1`), `A_AFTER_B` (`1`), and `EQUAL` (`0`) name comparator return values:

```ts
import type { Comparator } from 'ts-order';
import { A_AFTER_B, A_BEFORE_B, EQUAL } from 'ts-order/comparator';

const shortFirst: Comparator<string> = (a, b) =>
	a.length < b.length ? A_BEFORE_B : a.length > b.length ? A_AFTER_B : EQUAL;
```

## `ts-order/match`

Use [ts-pattern](https://github.com/gvergnaud/ts-pattern) to group items in case order. Each item belongs to the first case it matches.

For this entry point, install `ts-pattern` 5.x (5.5 or later). If you use TypeScript, use version 5.4 or later.

```bash
npm install ts-pattern@^5.5.0
```

```ts
import { P } from 'ts-pattern';
import { Order } from 'ts-order';
import { match } from 'ts-order/match';

type Shape =
	| { kind: 'square'; id: number; side: number }
	| { kind: 'circle'; id: number; radius: number }
	| { kind: 'triangle'; id: number };

const byRadius = Order.by((c: { radius: number }) => c.radius);

const byShape = match<Shape>()
	.with({ kind: 'square' }, (o) => o.by((s) => s.side, 'desc'))
	.with({ kind: 'circle', radius: P.number.gt(10) })
	.with({ kind: 'circle' }, byRadius)
	.with({ kind: 'triangle' })
	.exhaustive()
	.by((s) => s.id);
```

Sort squares by decreasing side length. Circles with a radius over 10 come next, followed by the remaining circles in ascending radius order. Triangles come last. The final `.by()` breaks ties by `id`.

TypeScript narrows the item type in each case. For example, `s` in the first callback is a square. See the [ts-pattern reference](https://github.com/gvergnaud/ts-pattern#patterns) for more patterns.

| Method                                | Behavior                                                                       |
| ------------------------------------- | ------------------------------------------------------------------------------ |
| `.with(pattern, build?)`              | Group items that match `pattern`.                                              |
| `.with(pattern, pattern2, …, build?)` | Group items that match any of the patterns.                                    |
| `.with(pattern, guard, build)`        | Group items that match `pattern` and pass `guard`. This form requires `build`. |
| `.when(predicate, build?)`            | Group items that pass `predicate`.                                             |
| `.otherwise(build?)`                  | Group the remaining items and return the `Order`.                              |
| `.exhaustive()`                       | Return the `Order`. TypeScript reports an error if any cases are missing.      |

For `build`, pass an existing `Order` or a callback that receives an empty `Order` for the group. You can reuse an order for a wider type, such as `Order<{ radius: number }>`. If you omit `build`, only later steps break ties within the group.

- Use `match(order)` to sort by an existing order before grouping.
- Add steps after `.otherwise()` or `.exhaustive()` to break ties in all groups. `reverse()` preserves group order.
- A test like `P.number.gt(10)` does not count toward exhaustiveness. Add a case for the remaining values or use `.otherwise()`.
- `.exhaustive()` checks coverage at compile time. At runtime, unmatched items sort last.

## Types

Exported from `ts-order`:

| Type                          | Meaning                                                                        |
| ----------------------------- | ------------------------------------------------------------------------------ |
| `Comparator<T>`               | `(a: T, b: T) => number`                                                       |
| `Direction`                   | `'asc' \| 'desc'`                                                              |
| `KeyOptions<K, T>`            | Options for `by`: `direction`, `compare`, `predicate`, `nulls`                 |
| `KeyOptionsWithCompare<K, T>` | Same as `KeyOptions`, with a required `compare` function                       |
| `Comparable`                  | Key types accepted by default comparison (see [Sorting rules](#sorting-rules)) |

## Upgrading and benchmarks

See [Upgrading](UPGRADING.md) for migration instructions and the [changelog](CHANGELOG.md) for release notes.

Compare [sorting speed and bundle size](BENCHMARKS.md) or [complex orders](benchmarks/complex.md). To run the benchmarks, see the [benchmark guide](benchmarks/README.md).

## License

MIT
