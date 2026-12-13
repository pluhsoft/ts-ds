# ts-ds 📚

A powerful, convenient and lightweight library of data structures and algorithms in TypeScript.

## 🎯 Description

This library provides optimized implementations of popular data structures and algorithms that every developer needs. Written in TypeScript with full type support.

📖 **Documentation: [pluhsoft.com/open-source/ts-ds](https://pluhsoft.com/open-source/ts-ds)** — every
algorithm explained step by step, with an interactive visualizer.

## 📦 Installation

```bash
npm install ts-ds
```

## 🚀 Usage

```typescript
import { quickSort, sort } from 'ts-ds';

const numbers = [64, 34, 25, 12, 22, 11, 90];
quickSort(numbers); // sorts the array itself
console.log(numbers); // [11, 12, 22, 25, 34, 64, 90]

// Custom order, any element type
const people = [
  { name: 'Ann', age: 30 },
  { name: 'Bob', age: 20 },
];
sort.merge(people, (a, b) => a.age - b.age); // merge sort is stable

// Keep the original: sort a copy
const original = [3, 1, 2];
const copy = [...original];
sort.heap(copy, (a, b) => b - a); // copy: [3, 2, 1], original: [3, 1, 2]
```

Works with ES modules and CommonJS, in Node.js 18+ and bundlers. The package is side-effect free:
with named imports bundlers keep only the algorithms you use (`quickSort` alone is ~0.6 kB
minified), while the `sort` object includes all of them.

```typescript
import { quickSort } from 'ts-ds'; // ES modules
import { quickSort } from 'ts-ds/sort'; // sorting algorithms only
import { trace } from 'ts-ds/trace'; // tracing only
const { quickSort } = require('ts-ds'); // CommonJS
```

### Your first sort

```ts
import { quickSort } from 'ts-ds';

const numbers = [5, 2, 4, 6, 1, 3];
quickSort(numbers);
console.log(numbers); // [1, 2, 3, 4, 5, 6]
```

> **Warning: sorting changes the array.**
>
> Every sorting function sorts the array **in place** and returns nothing (`void`). This is the same
> convention as `list.sort()` in Python or `Arrays.sort()` in Java: a function either changes data or
> returns a result, never both ([command–query separation](https://en.wikipedia.org/wiki/Command%E2%80%93query_separation)).
>
> ```ts
> const sorted = quickSort(numbers); // TypeScript error: quickSort returns void
> ```
>
> To keep the original array, sort a copy:
>
> ```ts
> const copy = [...numbers];
> quickSort(copy);
> ```

### Custom order

Comparison sorts take an optional comparator, exactly like `Array.prototype.sort`: it returns a
negative number if `a` goes first, a positive number if `b` goes first, and `0` if they are equal.

```ts
import { mergeSort } from 'ts-ds';

const people = [
  { name: 'Ann', age: 30 },
  { name: 'Bob', age: 20 },
  { name: 'Eve', age: 30 },
];

mergeSort(people, (a, b) => a.age - b.age);
// Bob (20), Ann (30), Eve (30) — merge sort is stable, so Ann stays before Eve

mergeSort(people, (a, b) => b.age - a.age); // descending
```

Without a comparator values are sorted in ascending order with `<`. Strings are compared by UTF-16
code units (`'B' < 'a'`); use `(a, b) => a.localeCompare(b)` for alphabetical order. `NaN` goes to
the end.

### Ways to import

```ts
import { quickSort, heapSort } from 'ts-ds'; // named functions
import { sort } from 'ts-ds'; // all algorithms: sort.quick, sort.heap, …
import { quickSort } from 'ts-ds/sort'; // sorting only
const { quickSort } = require('ts-ds'); // CommonJS
```

Named imports let bundlers drop the algorithms you don't use. The `sort` object is convenient for
experiments and comparisons, but always includes every algorithm.

### Tracing and metadata

`trace` runs any sorting function and records every comparison and every change of the array —
without changing the algorithm. It is the basis for visualizations and a handy tool for lab work:
count comparisons, check a hand-made trace, compare algorithms on the same data.

```ts
import { bubbleSort, trace } from 'ts-ds';

const { input, output, steps, stats } = trace(bubbleSort, [3, 1, 2]);

output; // [1, 2, 3] — the input array is not modified
stats; // { comparisons: 3, reads: 10, writes: 4, swaps: 2 }
steps;
// [
//   { type: 'compare', values: [3, 1], indices: [0, 1], result: 1 },
//   { type: 'swap', i: 0, j: 1 },
//   { type: 'compare', values: [3, 2], indices: [1, 2], result: 1 },
//   { type: 'swap', i: 1, j: 2 },
//   { type: 'compare', values: [1, 2], indices: [0, 1], result: -1 },
// ]
```

Steps are of three kinds:

| Step      | Meaning                                                                                                    |
| --------- | ---------------------------------------------------------------------------------------------------------- |
| `compare` | The comparator was called with `values`; `indices` are their positions in the array.                       |
| `swap`    | Elements at `i` and `j` were exchanged.                                                                    |
| `write`   | `value` was written at `index` (a shift in insertion sort, a merge step, …); `previous` is what was there. |

#### Replay

`replay(input, steps, count)` returns the array after the first `count` steps — every frame of an
animation:

```ts
import { replay } from 'ts-ds';

replay(input, steps, 0); // [3, 1, 2]
replay(input, steps, 2); // [1, 3, 2] — after the first swap
replay(input, steps); // [1, 2, 3]
```

#### Compare algorithms

`sortingAlgorithms` describes every algorithm: name, complexity, stability, whether it sorts in
place. Together with `trace` it gives a comparison table in a few lines:

```ts
import { sortingAlgorithms, trace } from 'ts-ds';

const data = [5, 2, 4, 6, 1, 3];
for (const algorithm of sortingAlgorithms) {
  if (algorithm.kind === 'comparison') {
    const { stats } = trace(algorithm.sort, data);
    console.log(algorithm.name, algorithm.complexity.average, stats.comparisons, stats.swaps);
  }
}
```

| Algorithm      | Average    | Comparisons | Swaps | Writes |
| -------------- | ---------- | ----------- | ----- | ------ |
| Bubble sort    | O(n²)      | 15          | 9     | 18     |
| Selection sort | O(n²)      | 15          | 3     | 6      |
| Insertion sort | O(n²)      | 12          | 0     | 14     |
| Shell sort     | O(n^1.25)  | 11          | 0     | 12     |
| Merge sort     | O(n log n) | 16          | 0     | 16     |
| Quick sort     | O(n log n) | 21          | 9     | 22     |
| Heap sort      | O(n log n) | 16          | 11    | 22     |

On six elements the "fast" algorithms are not faster yet — the difference appears on large arrays.
Try `n = 1000`.

#### How it works

The array is wrapped in a [`Proxy`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
that sees every read and write, and the comparator in a function that counts calls. The algorithms
are exactly the same functions you import, so the trace shows what really happens — and without
`trace` they run with no overhead.

Limitations:

- `indices` of a comparison are empty when a value does not come straight from the array: quick
  sort compares with a saved pivot, merge sort with elements of its buffer.
- Counting and radix sort do their work in auxiliary arrays; the trace shows only how the result is
  written back.

## 📋 Implementation Checklist

### 🔹 Fundamental Data Structures

#### Stack

- [ ] `push(value)`
- [ ] `pop()`
- [ ] `peek()`
- [ ] `isEmpty()`
- [ ] `size()`
- [ ] `clear()`

#### Queue

- [ ] `enqueue(value)`
- [ ] `dequeue()`
- [ ] `front()`
- [ ] `isEmpty()`
- [ ] `size()`
- [ ] `clear()`

#### LinkedList

- [ ] `add(value)` / `append(value)`
- [ ] `insertAt(index, value)`
- [ ] `removeAt(index)`
- [ ] `remove(value)`
- [ ] `get(index)`
- [ ] `indexOf(value)`
- [ ] `contains(value)`
- [ ] `size()`
- [ ] `clear()`
- [ ] `toArray()`

#### DoublyLinkedList

- [ ] `add(value)`
- [ ] `insertAt(index, value)`
- [ ] `remove(value)`
- [ ] `get(index)`
- [ ] `reverse()`

### 📊 Hash-based and Set Structures

#### HashMap / Dictionary

- [ ] `set(key, value)`
- [ ] `get(key)`
- [ ] `has(key)` / `containsKey(key)`
- [ ] `delete(key)`
- [ ] `keys()`
- [ ] `values()`
- [ ] `entries()`
- [ ] `size()`
- [ ] `clear()`

#### HashSet

- [ ] `add(value)`
- [ ] `has(value)`
- [ ] `delete(value)`
- [ ] `size()`
- [ ] `clear()`
- [ ] `toArray()`
- [ ] `union(otherSet)`
- [ ] `intersection(otherSet)`
- [ ] `difference(otherSet)`

### ⚙️ Heap and Priority Structures

#### Heap (Min/Max)

- [ ] `push(value)` / `insert(value)`
- [ ] `pop()` / `extractMin/Max()`
- [ ] `peek()`
- [ ] `size()`
- [ ] `isEmpty()`
- [ ] `heapify()`

### 🌳 Tree Data Structures

#### Binary Search Tree (BST)

- [ ] `insert(value)`
- [ ] `delete(value)`
- [ ] `search(value)` / `contains(value)`
- [ ] `inOrder()`
- [ ] `preOrder()`
- [ ] `postOrder()`
- [ ] `findMin()`
- [ ] `findMax()`
- [ ] `height()`
- [ ] `isBalanced()`

#### AVL Tree

- [ ] `insert(value)`
- [ ] `delete(value)`
- [ ] `search(value)`
- [ ] `getBalance(node)`

#### Trie

- [ ] `insert(word)`
- [ ] `search(word)`
- [ ] `startsWith(prefix)`
- [ ] `delete(word)`
- [ ] `getAllWords()`

### 🕸️ Graph Structures

#### Graph (Undirected & Directed)

- [ ] `addVertex(value)`
- [ ] `addEdge(from, to, weight?)`
- [ ] `removeVertex(value)`
- [ ] `removeEdge(from, to)`
- [ ] `getVertices()`
- [ ] `getNeighbors(vertex)`
- [ ] `hasVertex(value)`
- [ ] `hasEdge(from, to)`

#### Graph Algorithms

- [ ] `bfs(start)`
- [ ] `dfs(start)`
- [ ] `dijkstra(start)`
- [ ] `bellmanFord(start)`
- [ ] `floydWarshall()`
- [ ] `topologicalSort()`
- [ ] `kruskal()`
- [ ] `prim()`

### 🔀 Sorting and Searching Algorithms

| Algorithm | Function                           | Best       | Average      | Worst      | Memory   | Stable |
| --------- | ---------------------------------- | ---------- | ------------ | ---------- | -------- | ------ |
| Bubble    | `bubbleSort` / `sort.bubble`       | O(n)       | O(n²)        | O(n²)      | O(1)     | yes    |
| Selection | `selectionSort` / `sort.selection` | O(n²)      | O(n²)        | O(n²)      | O(1)     | no     |
| Insertion | `insertionSort` / `sort.insertion` | O(n)       | O(n²)        | O(n²)      | O(1)     | yes    |
| Shell     | `shellSort` / `sort.shell`         | O(n log n) | ≈ O(n^(5/4)) | O(n^(3/2)) | O(1)     | no     |
| Merge     | `mergeSort` / `sort.merge`         | O(n)       | O(n log n)   | O(n log n) | O(n)     | yes    |
| Quick     | `quickSort` / `sort.quick`         | O(n log n) | O(n log n)   | O(n²)      | O(log n) | no     |
| Heap      | `heapSort` / `sort.heap`           | O(n log n) | O(n log n)   | O(n log n) | O(1)     | no     |
| Counting  | `countingSort` / `sort.counting`   | O(n + k)   | O(n + k)     | O(n + k)   | O(n + k) | yes    |
| Radix     | `radixSort` / `sort.radix`         | O(d(n+10)) | O(d(n+10))   | O(d(n+10)) | O(n)     | yes    |

- Comparison sorts take an optional `compareFn(a, b)` like `Array.prototype.sort`. The default
  order is ascending; strings are compared by UTF-16 code units, `NaN` goes to the end.
- Counting and radix sort work with integers only (negative values are allowed) and throw a
  `TypeError` otherwise. `k` is `max - min + 1`, `d` is the number of decimal digits.
- Each algorithm has a page on the [documentation site](https://pluhsoft.com/open-source/ts-ds)
  with the idea, pseudocode, a worked example and complexity analysis.

#### Searching Algorithms

`linearSearch`, `binarySearch`, `exponentialSearch`, `interpolationSearch`, `lowerBound`,
`upperBound` — return the index of the first match or `-1`. See
[the documentation](https://pluhsoft.com/open-source/ts-ds).

## 📄 License

MIT

## 👤 Author

Andrei Pliukhaev

---

## 👨‍💻 For Developers

### Setup

Requires Node.js 24 (see [`.nvmrc`](.nvmrc)).

```bash
git clone https://github.com/pluhsoft/ts-ds.git
cd ts-ds
git switch develop
npm ci
```

### Scripts

```bash
npm run build          # compile to build/esm and build/cjs
npm test               # run tests once
npm run test:watch     # run tests in watch mode
npm run test:coverage  # tests with coverage report
npm run typecheck      # TypeScript without emitting files
npm run check:package  # exports and types for ESM, CommonJS and bundlers
npm run format         # format with Prettier
```

### Project Structure

```
src/
├── index.ts            # Main entry point
└── sort/
    ├── index.ts        # sort namespace
    ├── utils.ts        # compare and swap helpers
    ├── sort.test.ts    # shared tests for all algorithms
    └── <algorithm>/
        ├── <algorithm>.ts
        └── <algorithm>.test.ts
```

### Contributing and releases

Development follows Git Flow: `feature/*` → `develop` → `release/X.Y.Z` → `main` → npm.
See [CONTRIBUTING.md](CONTRIBUTING.md) for the full process and [CHANGELOG.md](CHANGELOG.md) for changes.
