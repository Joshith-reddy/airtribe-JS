# Expense Analyser

Run: `npm install`, then `node analyser.js`.

## 1. Warmup.js prediction and output
My prediction: (write yours here). It printed `undefined`, `99 1`, `3`, `true false`; the first line is `undefined` because `var a` is hoisted but not yet assigned. In Part B, `console.log(b)` throws `ReferenceError: Cannot access 'b' before initialization` because `let` stays in the temporal dead zone until its declaration runs.

## 2. Why did "Loop finished" print first?
`fs.readFile` hands the reading to Node's libuv thread pool and returns immediately. The callback can only run after the current synchronous code, including the loop, has finished.

## 3. How does tracker remember spent?
The returned `spend` function is a closure that keeps a reference to the variables of `createBudgetTracker`. So `spent` stays in memory as long as `tracker` can reach it.

## 4. The ^ and package-lock.json
`^` allows newer minor and patch versions of lodash, but not a new major version. `package-lock.json` records the exact installed versions so everyone gets the same dependency tree.
