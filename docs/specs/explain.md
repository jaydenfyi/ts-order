# Spec: explain how an order sorted an array

Status: proposed. A throwaway prototype ran against the real `Order` and produced every output in this spec.

## Problem statement

A test of a multi-step `Order` can only check the final array. When that array is wrong, or right for the wrong reason, the developer cannot see why. `compare` returns only a number. It does not say which step decided, what the two keys were, or whether a predicate or a null moved the item.

So the developer has to reason through every step by hand. That gets hard with `when()`, `map()`, `nulls` and `predicate`, because a predicate can skip a step, and a missing key can decide a step instead of the key value.

Three problems follow:

1. A failing test says "expected A before B" and nothing more. The developer must work out which step put B first.
2. A passing test can still depend on input order. If two items tie on every step, the stable sort keeps their input order. The test passes today and fails when someone shuffles the fixture.
3. A fixture can leave a step untested. If no pair of items ever reaches a step, that step never decides anything. A bug in it does not fail any test.

## Solution

Add a new entry point, `ts-order/explain`. It takes an order and an array and returns a full account of the sort. For each item, it gives the position, the key at each step, and the step that separated the item from its neighbor.

The main idea: an order compares one step at a time and stops at the first step that differs. So a sorted array is a tree. Step 0 splits the items into groups, step 1 splits each group, and so on. Each item's position is its path through that tree.

One small array holds the whole tree: for each pair of neighbors in the sorted output, the index of the step that split them. This is the same idea as the LCP array of a suffix array. Every other answer comes from it:

- The step that separates any two items is the earliest split between them.
- The groups at step k are runs of neighbors that tie on every step before k.
- An item's position is the sum, over steps, of the items that step placed before it.
- Step coverage is a count of how often each step split a pair, and how.

The explanation depends only on the order and the data. It does not record the comparisons that the engine's sort made. Those differ between engines, give about n·log n entries, and do not answer "why is this item here?".

The entry point has three functions:

- `decide(order, a, b)` traces one comparison, step by step, with a reason at each step.
- `explain(order, items)` sorts the items and returns the rows, the splits, and queries on them. Its `toString()` prints a table for inline snapshots.
- `assertOrdered(order, items)` throws an error that explains the first pair in the wrong order.

The prototype printed this table for an order of "active first, then EU users by score descending, then name":

```
pos  in  u.active ↓  when(u.region === "eu")  u.score ↓  u.name  split by
0    1   true        0                        9          "Ann"
1    4   ″           ″                        ″          "Eve"   u.name: "Ann" < "Eve"
2    2   ″           ″                        null       "Bob"   u.score ↓: null sorts last
3    3   ″           —                        —          "Dee"   when(u.region === "eu"): passes vs fails
4    6   ″           ″                        ″          "Gus"   u.name: "Dee" < "Gus"
5    0   false       —                        —          "Cy"    u.active ↓: true > false
```

A `″` cell means the row ties with the row above at that step. The ditto marks draw the tree. A `—` cell means the item failed the step's predicate, so the step did not read its key.

When two rows tie on every step, the table marks the second one with `⚠ input order (full tie)`.

`assertOrdered` gave this message for an array with Bob before Eve:

```
#5 Eve should come before #3 Bob (positions 2 and 1).
  = u.active ↓: tie (true vs true)
  = when(u.region === "eu"): tie
  ✗ u.score ↓: nulls (null vs 9)
```

## User stories

1. As a developer, I want to see which step put each item in its position, so that I can understand a sort result without tracing it by hand.
2. As a developer, I want to see each item's key at every step, so that I can check the selectors return what I expect.
3. As a developer, I want to know which step separated two neighbors, so that I can find the boundary between groups.
4. As a developer, I want to know which step separated any two items, not only neighbors, so that I can answer "why is A above B?" for items far apart.
5. As a developer, I want the reason for each decision (key, nulls, predicate, skipped, tie), so that I can tell a key comparison from a null or a predicate.
6. As a developer, I want the two keys that decided a pair, so that I can see the values behind the decision.
7. As a developer, I want to know when a step was skipped because neither item passed its predicate, so that I understand why a later step decided.
8. As a developer, I want to know when a null decided a pair, and whether nulls sort first or last, so that I do not mistake a null for a small or large value.
9. As a developer, I want the trace of one comparison between two items, so that I can debug a single pair without sorting an array.
10. As a developer, I want each item's input index next to its sorted position, so that I can see how far it moved.
11. As a developer, I want to know how many items before an item each step placed there, so that I can see which steps drive its rank.
12. As a developer, I want a warning when two items tie on every step, so that I know the result depends on input order.
13. As a developer, I want a count of how often each step split a pair, so that I can see which steps my fixture exercises.
14. As a developer, I want a count of each reason per step, so that I know whether my fixture covers the nulls branch and both predicate branches.
15. As a developer, I want to find steps that never decide anything for my data, so that I can add fixture items or remove a redundant step.
16. As a test author, I want a plain-text table that is stable across runs, so that I can store it in an inline snapshot.
17. As a test author, I want to choose how each item prints in the table, so that the snapshot shows an id or name instead of the full object.
18. As a test author, I want an assertion that throws when an array is not in order, so that I can check an array that came from somewhere else, such as an API or a database.
19. As a test author, I want that assertion's message to show the step trace for the first wrong pair, so that the failure tells me which step disagrees.
20. As a test author, I want the assertion to work in any test runner, so that I do not need a plugin for Vitest or Jest.
21. As a developer, I want readable step labels taken from my selectors, so that I do not have to name every step.
22. As a developer, I want `when()` guard steps labeled with their predicate, so that I can tell a guard from a key step.
23. As a developer, I want the direction shown in each step label, so that I can read `>` and `<` correctly for descending steps.
24. As a developer, I want explain to work on a compiled order and under `import 'ts-order/compile'`, so that I can explain the same order my app uses.
25. As a developer, I want explain to give the same order as `order.sort`, so that the explanation describes my real result.
26. As a developer with a custom `compare`, I want a warning when two neighbors are in an order that `compare` rejects, so that I find a comparator that contradicts itself.
27. As a library user who never imports explain, I want the main entry to stay the same size, so that this feature costs me nothing.
28. As a developer, I want the explanation as plain data, so that I can build my own view, such as a devtools panel or an HTML page.

## Implementation decisions

### Module and packaging

- The feature is a new entry point, `ts-order/explain`, with its own build entry, export map entry and size-limit entry.
- The main entry, `ts-order/comparator` and the compile entries do not change. Their size limits stay as they are.
- The module reads an order's private steps by property name, the same way `compile()` does. This also works for an order from another copy of the package.
- The module has no runtime dependencies and no test runner code.

### Rules must match `compareKeys`

- `decide` repeats the rules of `compareKeys` and `Order#compare`: predicate first, then nulls, then the custom comparator or `<` and `>`, then direction. A `NaN` result from a custom comparator counts as a tie.
- The hot path does not change. `compareKeys` keeps returning a number. A shared version that returns reasons would slow every sort.
- Because the rules exist twice, a property test must hold them together (see Testing decisions).

### Data shapes

This type shape comes from the prototype, trimmed to the decisions:

```ts
type Reason = 'key' | 'nulls' | 'predicate' | 'skipped' | 'tie';

type StepOutcome = {
	step: number; // index into the order's steps
	reason: Reason;
	a: unknown; // the key, or the predicate result for 'predicate' and 'skipped'
	b: unknown;
	result: -1 | 0 | 1; // after direction and nulls
};

type Decision = {
	decidedBy: number | 'input order';
	result: -1 | 0 | 1;
	trace: StepOutcome[]; // ends at the deciding step, or covers all steps on a full tie
};

type Cell = { passes: false } | { passes: true; key: unknown };

type Explanation<T> = {
	steps: { label: string; direction: 'asc' | 'desc'; nulls?: 'first' | 'last' }[];
	rows: { item: T; input: number; cells: Cell[] }[]; // in sorted order
	splits: Decision[]; // splits[p] compares rows[p] and rows[p + 1]
	why(position: number): Record<string, number>; // step label or 'input order' -> items placed before
	between(i: number, j: number): number | 'input order';
	coverage(): {
		steps: { label: string; decided: number; reasons: Partial<Record<Reason, number>> }[];
		inputOrder: number; // neighbor pairs left to input order
	};
	toString(options?: { show?: (item: T) => string }): string;
};
```

### Behavior of `explain`

- `explain` sorts indexes with `order.compare`. `Array.prototype.sort` is stable, so the rows match `order.sort(items)`. An existing property test already checks that `sort` and `slice().sort(compare)` agree.
- `explain` does not change the input array.
- A cell for a failed predicate does not read the key. `Order#sort` behaves the same way.
- `splits` has one entry per neighbor pair, so it has n - 1 entries.
- `between(i, j)` returns the smallest split index between rows i and j.
- `why(position)` walks back from the row and keeps the smallest split index seen so far. Each earlier row counts toward that step. This is O(n) per call.
- If a split has `result` 1, `compare` puts the lower row first. A consistent comparator never does this. `toString` marks the pair, and `coverage` counts it.
- Selectors run more often than in `sort`. explain is for tests and debugging, so this is acceptable. The docs must say so.

### Step labels

- The default label comes from the selector's source text, from `fn.toString()`. For `(u) => u.lastName` the label is `u.lastName`.
- A descending step gets a `↓` suffix.
- A `when()` guard step has the key `() => 0` and a predicate. Its label is `when(<predicate source>)`.
- Steps added by `map()` wrap the original selector in a closure, so their source text is the wrapper. In the first version their label is `map(…)`. See the open questions.
- Minified code gives minified labels. explain is for tests, so this is acceptable.

### Behavior of `assertOrdered`

- `assertOrdered(order, items, options?)` checks each neighbor pair with `decide`. It throws on the first pair where `result` is 1.
- The error message names both items, their positions, and the trace up to the deciding step.
- The thrown error carries the `Decision`, so a test can inspect it.
- A tie between neighbors passes. To require a total order, a test checks `coverage().inputOrder` instead.
- `options.show` formats items in the message, as in `toString`.

### Table format

- The columns are position, input index, one column per step, the split reason, and the item.
- A cell that ties with the row above prints `″`. A skipped cell prints `—`. Dates print as ISO dates and strings print quoted.
- The split column says the step label and the comparison, such as `u.name: "Ann" < "Eve"`. It uses `>` for descending steps.
- The output must be the same on every run for the same input, so that snapshots stay stable.

## Testing decisions

A good test here checks what a user sees: the decision, the rows, the table text and the thrown message. It does not check internal helpers or the order of calls to selectors.

The tests use one seam: the public functions of `ts-order/explain`. They do not need a new seam in `Order`.

- **Agreement with `compare`.** A fast-check property checks that `decide(order, a, b).result` has the same sign as `order.compare(a, b)` for every generated order and pair. It uses the step and item generators in the existing properties test file, which cover directions, nulls, custom comparators and `when()`-style predicates. This test is the main defense against drift between the two copies of the rules.
- **Agreement with `sort`.** A property checks that `explain(order, items).rows` gives the same items as `order.sort(items)`.
- **Split facts.** A property checks that `between(i, j)` equals `decide(order, rows[i], rows[j]).decidedBy` for every pair, and that the counts from `why(p)` add up to p.
- **Compiled orders.** A test runs `explain` on `compile(order)` and checks that the rows match the plain order. The compile tests already do the same comparison for `sort` and `compare`.
- **Table and messages.** Inline snapshot tests cover `toString` and the `assertOrdered` message for each reason: key, nulls first and last, predicate, skipped, and full tie. The README tests already pin example output this way.
- **Inconsistent comparator.** A test uses a comparator that contradicts itself and checks that `toString` and `coverage` flag the pair.
- **Size.** A new size-limit entry covers the explain entry. The existing entries must not change.

## Out of scope

- Recording the comparisons that the engine's sort makes.
- What-if analysis, such as "which items move if I drop or flip step 2". `decide` makes this easy to add later.
- An interactive HTML or devtools view. The data shapes support one later.
- A full consistency check of a custom comparator over all triples of items. explain flags only neighbor pairs that contradict the comparator.
- Matchers for a specific test runner, such as a Vitest `expect.extend` matcher. `assertOrdered` covers the need in any runner.
- Explaining comparators built with `ts-order/comparator`. Those are plain functions with no steps to read.
- Any change to `Order`, `compile()` or `import 'ts-order/compile'`.

## Further notes

### Open questions

1. **Labels for `map()` steps.** To show the real selector, the builders must store something extra on each step, for example a label or the outer function. This costs a few bytes in the main entry, which has a 900 B limit. A `label` option on `by()` would cost a little more and let users name computed keys. The first version can ship with `map(…)` labels and decide this later.
2. **Entry name.** `ts-order/explain` reads as a debugging tool. `ts-order/testing` reads as a test tool, and coverage and `assertOrdered` lean that way. This spec uses `explain`.

### Ideas the exploration rejected

- **Trace the sort's comparisons.** The trace changes with the engine and the input order, and it is long. The split array answers the same questions with n - 1 entries.
- **Make `compareKeys` return reasons.** This would put work on the hot path of every sort for a feature only tests use.

### Prior decisions this spec respects

- The project chose simplicity over small speed gains, and keeps the main entry small. This feature lives in its own entry and adds nothing to the main entry.
