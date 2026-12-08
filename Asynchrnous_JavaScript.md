# Asynchronous JavaScript Cheatsheet

Notes on how JS runs code, how async works under the hood, and how to use Promises properly.


---

## 1. How JS executes code

JavaScript is **single threaded**. It has one call stack, so it can do only one thing at a time.

When a script runs, the engine (V8, SpiderMonkey, etc.) creates a **Global Execution Context (GEC)**. Every function call creates a new **Function Execution Context** on top of it.

Each execution context goes through two phases:

| Phase | What happens |
|---|---|
| Memory creation | Variables and functions are allocated memory. `var` is set to `undefined`, function declarations are stored fully (this is hoisting). `let` and `const` are hoisted but stay in the temporal dead zone. |
| Code execution | Code runs line by line, values get assigned, functions get called. |

```js
var a = 10;

function square(n) {
  return n * n;
}

var result = square(a);
console.log(result); // 100
```

What the call stack looks like:

```
1. Global EC pushed          -> a = undefined, square = fn, result = undefined
2. a = 10
3. square(10) called         -> new EC pushed on top
4. square returns 100        -> its EC popped
5. result = 100
6. console.log(result)       -> pushed, runs, popped
7. Script done               -> Global EC popped
```

The **call stack** is LIFO (last in, first out). If something takes a long time on the stack, nothing else can run, and the page freezes.

---

## 2. Sync vs Async

**Synchronous**: each line waits for the previous one to finish. Execution is in order.

```js
console.log("one");
console.log("two");
console.log("three");
// one, two, three
```

**Asynchronous**: long running work is handed off, and the rest of the code keeps going. When the work is finished, the result is handled later.

```js
console.log("one");

setTimeout(function () {
  console.log("two");
}, 1000);

console.log("three");
// one, three, two
```

| | Sync | Async |
|---|---|---|
| Order | Top to bottom | Not guaranteed to match code order |
| Blocking | Yes, blocks the thread | No, thread stays free |
| Good for | Quick calculations | Network calls, timers, file reads, user events |

Why it matters: if `fetch` was synchronous, the whole page would hang until the server replied.

---

## 3. Ways to make code async

1. **Timers**: `setTimeout`, `setInterval`
2. **Callbacks**: pass a function to be called later
3. **Event listeners**: `click`, `load`, `keydown`
4. **Promises**: `.then / .catch`
5. **async / await**: cleaner syntax on top of promises
6. **Network APIs**: `fetch`, `XMLHttpRequest`
7. **Microtask scheduling**: `queueMicrotask`

```js
// 1. timer
setTimeout(() => console.log("after 500ms"), 500);

// 2. callback
function loadData(cb) {
  setTimeout(() => cb("data is here"), 300);
}
loadData(function (d) {
  console.log(d);
});

// 3. event listener
document.querySelector("#btn").addEventListener("click", () => {
  console.log("clicked");
});

// 4. promise
fetch("https://jsonplaceholder.typicode.com/todos/1")
  .then((res) => res.json())
  .then((todo) => console.log(todo));

// 5. async / await
async function getTodo() {
  const res = await fetch("https://jsonplaceholder.typicode.com/todos/1");
  const todo = await res.json();
  console.log(todo);
}
getTodo();

// 7. microtask
queueMicrotask(() => console.log("runs after current sync code"));
```

Important: just writing a callback does **not** make something async. `[1,2,3].map(cb)` is fully synchronous. Code is async only when something like a timer, a network call or an event decides when the callback runs.

---

## 4. Web Browser APIs

JS itself (the engine) has no idea about timers, the DOM or the network. Those come from the **environment** (browser or Node). In the browser they are called Web APIs.

| API | Used for |
|---|---|
| `setTimeout` / `setInterval` | Timers |
| `fetch` / `XMLHttpRequest` | Network requests |
| DOM (`document`, events) | Reading and changing the page, click events |
| `localStorage` / `sessionStorage` | Saving data in the browser |
| `Geolocation` | User location |
| `console` | Logging |
| `Web Workers` | Running JS on a separate thread |
| `IndexedDB`, `WebSockets`, `Canvas`... | Storage, live connections, drawing |

How they fit in:

```js
console.log("start");

setTimeout(() => {
  console.log("timer done");
}, 2000);

console.log("end");
```

1. `console.log("start")` runs on the call stack.
2. `setTimeout` is **not** JS. The call stack hands the timer to the browser's Web API and moves on.
3. `console.log("end")` runs.
4. After 2s the browser puts the callback in the **callback queue**.
5. The event loop moves it onto the call stack when the stack is empty.

Output: `start`, `end`, `timer done`.

---

## 5. Event loop

The event loop is the thing that keeps checking: *"is the call stack empty? if yes, is there anything waiting in the queues?"* If so, it pushes the next task onto the stack.

The pieces:

```
        +-------------+        +----------------+
        | Call Stack  | <----> |  Web APIs      |
        +-------------+        | (timers, DOM,  |
              ^                |  fetch ...)    |
              |                +----------------+
        +-----------+                 |
        | Event Loop|                 v
        +-----------+         +------------------+
          ^        ^           | Macrotask queue  |  <- setTimeout, events, setInterval
          |        |           +------------------+
          |        +-----------+------------------+
          +--------------------| Microtask queue  |  <- promise .then/.catch/.finally, queueMicrotask
                               +------------------+
```

Rules:

1. Run all the sync code on the call stack first.
2. When the stack is empty, run **every** microtask (microtask queue is emptied completely).
3. Then take **one** macrotask, run it, then check microtasks again.
4. Repeat.

So microtasks (promises) always beat macrotasks (timers), even a `setTimeout` with `0`.

```js
console.log("1 - sync");

setTimeout(() => {
  console.log("4 - timeout (macrotask)");
}, 0);

Promise.resolve().then(() => {
  console.log("3 - promise (microtask)");
});

console.log("2 - sync");
```

Output:

```
1 - sync
2 - sync
3 - promise (microtask)
4 - timeout (macrotask)
```

A trickier one:

```js
setTimeout(() => console.log("timeout 1"), 0);

Promise.resolve()
  .then(() => {
    console.log("promise 1");
    setTimeout(() => console.log("timeout inside promise"), 0);
  })
  .then(() => console.log("promise 2"));

setTimeout(() => console.log("timeout 2"), 0);

console.log("sync");
```

Output:

```
sync
promise 1
promise 2
timeout 1
timeout 2
timeout inside promise
```

Note: `setTimeout(fn, 1000)` means "wait **at least** 1000ms", not exactly. If the stack is busy, it runs later.

```js
// blocking the stack: the timeout cannot fire on time
setTimeout(() => console.log("I wanted 0ms"), 0);

const start = Date.now();
while (Date.now() - start < 3000) {
  // busy wait, do not do this in real code
}
console.log("finally done blocking");
// "I wanted 0ms" shows up only after 3 seconds
```

---

## 6. Callback hell

When async tasks depend on each other and you use callbacks, you keep nesting them. The code drifts to the right (the "pyramid of doom") and becomes hard to read, debug and change.

```js
getUser(1, function (err, user) {
  if (err) return console.log(err);

  getPosts(user.id, function (err, posts) {
    if (err) return console.log(err);

    getComments(posts[0].id, function (err, comments) {
      if (err) return console.log(err);

      getLikes(comments[0].id, function (err, likes) {
        if (err) return console.log(err);

        console.log(likes);
      });
    });
  });
});
```

Problems:

- Hard to read, hard to follow the flow
- Error handling repeated at every level
- Hard to reuse or reorder steps
- Easy to miss an `if (err)` and swallow an error
- Running things in parallel gets messy

---

## 7. Inversion of control

With callbacks, you hand **your** function to someone else's code and trust them to call it correctly. You lose control of your program's flow.

```js
// payment library is written by someone else
paymentLib.charge(card, amount, function onSuccess() {
  orderService.createOrder(cart);   // we are trusting charge() to call this properly
});
```

Things that can go wrong, and you cannot stop any of them:

- Callback is called **twice** (customer charged and order created twice)
- Callback is **never** called (order hangs forever)
- Callback is called **too early** or **too late**
- Callback is called **synchronously** sometimes and async other times
- Errors get swallowed, or wrong arguments get passed

Promises fix this. Instead of giving your function away, the async function gives you back a **promise object**, and you attach your handler to it. A promise settles only once and its value cannot change after that.

```js
const paymentPromise = paymentLib.charge(card, amount);

paymentPromise.then(function () {
  orderService.createOrder(cart);   // guaranteed to run at most once
});
```

---

## 8. Promises

### What is a Promise?

A promise is an object that represents the **eventual result** (success value or failure reason) of an async operation. Think of it like a token at a food counter: you do not have the food yet, but you hold something that will turn into the food or into an "out of stock" message.

### How to create one

```js
const myPromise = new Promise(function (resolve, reject) {
  // do the async work here
  const ok = true;

  setTimeout(function () {
    if (ok) {
      resolve("it worked");
    } else {
      reject(new Error("something broke"));
    }
  }, 1000);
});
```

- The function passed in is called the **executor**. It runs immediately and synchronously.
- `resolve(value)` makes the promise fulfilled.
- `reject(reason)` makes the promise rejected.
- Always reject with an `Error` object, not a plain string, so you get a stack trace.
- Only the first call of `resolve` / `reject` counts. Later calls are ignored.
- If the executor throws, the promise gets rejected automatically.

### States of a promise

| State | Meaning | Value |
|---|---|---|
| `pending` | Initial state, work still going on | `undefined` |
| `fulfilled` | Completed successfully | the resolved value |
| `rejected` | Failed | the reason (error) |

```
            resolve(value)
         +----------------> fulfilled
pending -+
         +----------------> rejected
            reject(error)
```

Fulfilled and rejected together are called **settled**. Once settled, a promise never changes state again.

```js
const p = new Promise((resolve) => setTimeout(() => resolve(42), 1000));

console.log(p); // Promise { <pending> }

setTimeout(() => console.log(p), 1500); // Promise { 42 }  (fulfilled)
```

### How to consume a promise

Use `.then()` for success and `.catch()` for failure.

```js
function wait(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

wait(1000).then(function () {
  console.log("1 second passed");
});
```

With both handlers:

```js
function getRandomNumber() {
  return new Promise((resolve, reject) => {
    const n = Math.floor(Math.random() * 10);
    if (n > 4) resolve(n);
    else reject(new Error("number too small: " + n));
  });
}

getRandomNumber()
  .then((n) => console.log("got", n))
  .catch((err) => console.log("failed:", err.message));
```

`.then(onFulfilled, onRejected)` also takes a second argument, but `.catch()` is preferred because it also catches errors thrown inside `onFulfilled`.

With a real API:

```js
fetch("https://jsonplaceholder.typicode.com/users/1")
  .then((response) => response.json())   // response.json() also returns a promise
  .then((user) => console.log(user.name))
  .catch((err) => console.log("request failed", err));
```

Note: `fetch` only rejects on network failure. A 404 or 500 is still a fulfilled promise, so check `response.ok`:

```js
fetch(url)
  .then((res) => {
    if (!res.ok) throw new Error("HTTP " + res.status);
    return res.json();
  })
  .then((data) => console.log(data))
  .catch((err) => console.log(err.message));
```

---

## 9. Promise chaining

`.then()` always returns a **new promise**. That is what makes chaining possible.

What the next `.then` receives depends on what you return from the previous one:

| Return from `.then` | Next `.then` gets |
|---|---|
| A plain value | That value |
| Nothing (`undefined`) | `undefined` |
| A promise | The value that promise resolves with (it waits for it) |
| Throw an error | Skips to the nearest `.catch` |

```js
Promise.resolve(2)
  .then((n) => n * 2)       // 4
  .then((n) => n + 10)      // 14
  .then((n) => {
    console.log(n);         // 14
    // forgot to return, so next one gets undefined
  })
  .then((n) => console.log(n)); // undefined
```

**Common mistake:** forgetting `return` inside `.then`. Then the chain does not wait for your async work.

```js
// wrong, second then runs without waiting
getUser(1)
  .then((user) => {
    getPosts(user.id);          // no return!
  })
  .then((posts) => console.log(posts)); // undefined

// right
getUser(1)
  .then((user) => {
    return getPosts(user.id);
  })
  .then((posts) => console.log(posts));
```

### Consuming multiple promises by chaining (sequential)

The callback hell example from before, flattened:

```js
function getUser(id) {
  return new Promise((resolve) => {
    setTimeout(() => resolve({ id: id, name: "Ravi" }), 500);
  });
}

function getPosts(userId) {
  return new Promise((resolve) => {
    setTimeout(() => resolve([{ id: 11, title: "First post", userId }]), 500);
  });
}

function getComments(postId) {
  return new Promise((resolve) => {
    setTimeout(() => resolve(["nice", "good one"]), 500);
  });
}

getUser(1)
  .then((user) => {
    console.log("user:", user.name);
    return getPosts(user.id);
  })
  .then((posts) => {
    console.log("posts:", posts.length);
    return getComments(posts[0].id);
  })
  .then((comments) => {
    console.log("comments:", comments);
  })
  .catch((err) => {
    console.log("something failed", err);
  });
```

This runs one after another, so total time is about 1500ms. Use this when each step needs the result of the previous one.

### Consuming multiple promises with `Promise.all` (parallel)

If the calls are **independent**, run them together.

```js
const p1 = getUser(1);
const p2 = getPosts(1);
const p3 = getComments(11);

Promise.all([p1, p2, p3])
  .then((results) => {
    const [user, posts, comments] = results;   // same order as the input array
    console.log(user, posts, comments);
  })
  .catch((err) => console.log("one of them failed:", err));
```

Total time is about 500ms (the slowest one), not 1500ms.

More on `Promise.all` in [section 12](#12-promise-static-methods).

---

## 10. Error handling

### `.catch`

`.catch(fn)` is the same as `.then(undefined, fn)`. It catches a rejection from **anything above it** in the chain.

```js
doSomething()
  .then((a) => doSecond(a))
  .then((b) => doThird(b))
  .catch((err) => {
    console.log("error from any of the above:", err.message);
  });
```

### `.finally`

`finally` runs whether the promise was fulfilled or rejected. Good for cleanup like hiding a loader.

```js
showSpinner();

fetch("/api/data")
  .then((res) => res.json())
  .then((data) => render(data))
  .catch((err) => showError(err.message))
  .finally(() => {
    hideSpinner();     // runs in both cases
  });
```

Points about `finally`:

- It gets **no arguments** (it does not know if it was success or failure).
- Its return value is ignored, the original value or error passes through.
- If `finally` itself throws or returns a rejected promise, that new error replaces the original.

```js
Promise.resolve("hello")
  .finally(() => "ignored")
  .then((v) => console.log(v)); // hello
```

### What happens when an error is thrown inside `.then` and there IS a `.catch`

The chain skips all the remaining `.then`s and jumps to the first `.catch` below.

```js
Promise.resolve(1)
  .then((n) => {
    console.log("then 1:", n);
    throw new Error("boom");
  })
  .then(() => {
    console.log("then 2");          // skipped
  })
  .catch((err) => {
    console.log("caught:", err.message);   // caught: boom
  });
```

Output:

```
then 1: 1
caught: boom
```

After a `.catch` handles the error (and does not throw again), the chain **continues normally** with a fulfilled promise:

```js
Promise.reject(new Error("fail"))
  .catch((err) => {
    console.log("handled:", err.message);
    return "recovered";
  })
  .then((v) => console.log("next then:", v));
// handled: fail
// next then: recovered
```

If you want the error to keep travelling, rethrow it inside the catch:

```js
.catch((err) => {
  console.log("logging it");
  throw err;
})
```

### What happens when an error is thrown inside `.then` and there is NO `.catch`

The promise returned ends up rejected and nothing handles it. This is an **unhandled promise rejection**.

```js
Promise.resolve(1).then(() => {
  throw new Error("nobody is catching me");
});
```

- **Browser:** `Uncaught (in promise) Error: nobody is catching me` shows in the console, and an `unhandledrejection` event fires on `window`.
- **Node.js (v15 and above):** the process **crashes** with exit code 1. Older versions only printed a warning.

```js
// last resort safety nets, not a replacement for .catch
window.addEventListener("unhandledrejection", (e) => {
  console.log("unhandled:", e.reason);
});

// Node
process.on("unhandledRejection", (reason) => {
  console.log("unhandled:", reason);
});
```

### Why must `.catch` be placed towards the end?

Because `.catch` only handles errors from the promises **above** it, not below.

```js
// catch in the middle
step1()
  .then(step2)
  .catch((err) => console.log("caught", err))
  .then(step3)       // if step3 throws, nobody catches it
  .then(step4);

// catch at the end
step1()
  .then(step2)
  .then(step3)
  .then(step4)
  .catch((err) => console.log("caught", err));   // covers step1 to step4
```

One `.catch` at the end covers the whole chain. Place a catch in the middle only if you intentionally want to recover from one step and go on (like using a default value).

```js
getUser(5)
  .catch(() => ({ id: 0, name: "guest" }))   // fallback on purpose
  .then((user) => getPosts(user.id))
  .then((posts) => render(posts))
  .catch((err) => showError(err));           // still keep one at the end
```

### Error handling with multiple promises

```js
Promise.all([getUser(1), getPosts(1)])
  .then(([user, posts]) => console.log(user, posts))
  .catch((err) => console.log("at least one failed:", err.message));
```

If you want each result no matter what, use `Promise.allSettled`, or put a `.catch` on each individual promise:

```js
const safe = (p) => p.catch((err) => ({ error: err.message }));

Promise.all([safe(getUser(1)), safe(getPosts(1))]).then((results) => {
  console.log(results);
});
```

### Why is error handling the most important part?

- Networks fail, servers go down, JSON is invalid, users go offline. Failure is normal, not rare.
- A rejected promise with no handler fails **silently in the browser** (just a console line) and **crashes the process in Node**.
- Because promises are async, a normal `try/catch` around the call does **not** catch the rejection:

```js
try {
  fetch("/bad-url").then((res) => res.json());   // rejection is NOT caught below
} catch (e) {
  console.log("never runs for async errors");
}
```

- The user sees an infinite spinner or a blank screen, and you get no clue why.
- Data can end up half updated (step 1 saved, step 2 failed, nothing rolled back).

Habit to build: every promise chain ends with a `.catch` (or sits inside `try/catch` with `await`).

---

## 11. Promisifying callback-based functions

"Promisify" means wrapping a callback style function so it returns a promise instead.

Pattern:

```js
function promisified(args) {
  return new Promise((resolve, reject) => {
    originalFunction(args, (err, result) => {
      if (err) reject(err);
      else resolve(result);
    });
  });
}
```

### `setTimeout`

`setTimeout` does not follow the `(err, result)` style, but wrapping is easy:

```js
function delay(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

delay(2000).then(() => console.log("2 seconds gone"));

// with a value
function delayWithValue(ms, value) {
  return new Promise((resolve) => setTimeout(() => resolve(value), ms));
}

delayWithValue(1000, "hello").then(console.log); // hello
```

### `fs.readFile` (Node.js)

Callback version:

```js
const fs = require("fs");

fs.readFile("notes.txt", "utf8", function (err, data) {
  if (err) {
    console.log("could not read file", err.message);
    return;
  }
  console.log(data);
});
```

Promisified by hand:

```js
const fs = require("fs");

function readFilePromise(path) {
  return new Promise((resolve, reject) => {
    fs.readFile(path, "utf8", (err, data) => {
      if (err) {
        reject(err);
      } else {
        resolve(data);
      }
    });
  });
}

readFilePromise("notes.txt")
  .then((text) => console.log(text))
  .catch((err) => console.log("could not read file", err.message));
```

Using Node's built-ins instead of writing it yourself:

```js
// option 1: util.promisify
const util = require("util");
const fs = require("fs");
const readFile = util.promisify(fs.readFile);

readFile("notes.txt", "utf8").then(console.log);

// option 2: the fs/promises module
const fsp = require("fs/promises");

fsp.readFile("notes.txt", "utf8").then(console.log);
```

`util.promisify` only works for functions that follow the Node style, error first callback as the **last** argument.

---

## 12. Promise static methods

### `Promise.resolve(value)`

Returns a promise that is already fulfilled with `value`. If you pass a promise, you get the same promise back.

```js
Promise.resolve(10).then((v) => console.log(v)); // 10

const p = Promise.resolve("hi");
console.log(Promise.resolve(p) === p); // true
```

Useful for starting a chain, or for making sure a function always returns a promise (for example when a value comes from cache).

```js
function getData(id) {
  if (cache[id]) return Promise.resolve(cache[id]);
  return fetch("/api/" + id).then((r) => r.json());
}
```

### `Promise.reject(reason)`

Returns a promise that is already rejected.

```js
Promise.reject(new Error("nope")).catch((err) => console.log(err.message)); // nope
```

Useful for early exits inside `.then`:

```js
function getUserAge(user) {
  if (!user) return Promise.reject(new Error("no user given"));
  return Promise.resolve(user.age);
}
```

### `Promise.all(iterable)`

Waits for **all** promises to fulfil. Gives an array of results in the **same order as the input** (not the order they finished). If **any one rejects**, the whole thing rejects immediately with that reason (fail fast). The other promises keep running, their results are just ignored.

```js
const a = delayWithValue(1000, "A");
const b = delayWithValue(500, "B");
const c = delayWithValue(700, "C");

Promise.all([a, b, c]).then((res) => console.log(res));
// after ~1000ms: ["A", "B", "C"]
```

```js
Promise.all([
  delayWithValue(500, "ok"),
  Promise.reject(new Error("failed fast")),
  delayWithValue(1000, "ok too"),
])
  .then((res) => console.log(res))
  .catch((err) => console.log(err.message)); // failed fast (right away)
```

An empty array resolves immediately with `[]`. Non-promise values in the array are treated as already resolved.

### `Promise.allSettled(iterable)`

Waits for **all** promises to settle, whether success or failure. It **never rejects**. Each result is an object:

- `{ status: "fulfilled", value: ... }`
- `{ status: "rejected", reason: ... }`

```js
Promise.allSettled([
  delayWithValue(300, "good"),
  Promise.reject(new Error("bad")),
  Promise.resolve(99),
]).then((results) => {
  console.log(results);
  // [
  //   { status: 'fulfilled', value: 'good' },
  //   { status: 'rejected',  reason: Error: bad },
  //   { status: 'fulfilled', value: 99 }
  // ]

  const failed = results.filter((r) => r.status === "rejected");
  console.log(failed.length + " failed");
});
```

Use it when you want to try everything and report on each (uploading 10 files, calling 5 independent APIs).

### `Promise.any(iterable)`

Resolves with the **first fulfilled** promise. Rejections are ignored unless **all** of them reject, then it rejects with an `AggregateError` (the list of reasons is in `err.errors`).

```js
Promise.any([
  Promise.reject(new Error("server 1 down")),
  delayWithValue(800, "server 2 replied"),
  delayWithValue(1200, "server 3 replied"),
]).then((first) => console.log(first)); // server 2 replied
```

```js
Promise.any([
  Promise.reject(new Error("a")),
  Promise.reject(new Error("b")),
]).catch((err) => {
  console.log(err.name);            // AggregateError
  console.log(err.errors.length);   // 2
});
```

Use it for "try several mirrors and take whichever answers first successfully".

### `Promise.race(iterable)`

Settles as soon as the **first promise settles**, either fulfilled or rejected. The first one to finish decides the result.

```js
Promise.race([
  delayWithValue(1000, "slow"),
  delayWithValue(300, "fast"),
]).then((v) => console.log(v)); // fast
```

Classic use, a timeout for a request:

```js
function timeout(ms) {
  return new Promise((_, reject) => {
    setTimeout(() => reject(new Error("timed out after " + ms + "ms")), ms);
  });
}

Promise.race([fetch("/api/slow"), timeout(3000)])
  .then((res) => console.log("got response"))
  .catch((err) => console.log(err.message));
```

(`race` does not cancel the losing promise, the fetch continues in the background. Use `AbortController` if you need to actually cancel.)

### Comparison

| Method | Resolves when | Rejects when | Result |
|---|---|---|---|
| `Promise.all` | all fulfil | any one rejects | array of values |
| `Promise.allSettled` | all settle | never | array of `{status, value/reason}` |
| `Promise.any` | first fulfils | all reject (`AggregateError`) | one value |
| `Promise.race` | first settles | first settled is a rejection | one value / reason |
| `Promise.resolve` | immediately | never | the value |
| `Promise.reject` | never | immediately | the reason |

---

13.  revision table

| Topic | One line summary |
|---|---|
| Call stack | Where JS runs code, one thing at a time |
| Sync | Runs in order, blocks until done |
| Async | Starts work now, handles result later |
| Web APIs | Browser provided features (timers, fetch, DOM) that run outside the JS engine |
| Event loop | Moves callbacks from queues to the call stack when the stack is empty |
| Microtask queue | Promise callbacks, runs before macrotasks |
| Macrotask queue | Timers, events, runs one per loop turn |
| Callback hell | Deeply nested callbacks, hard to read and maintain |
| Inversion of control | You give your callback to code you do not control |
| Promise | Object for a future value, states: pending, fulfilled, rejected |
| `.then` | Runs on success, returns a new promise |
| `.catch` | Handles rejection from anything above it |
| `.finally` | Cleanup, runs always, gets no value |
| Throw in `.then` | Skips to next `.catch`; if none, unhandled rejection |
| `.catch` at the end | So it covers the whole chain |
| `Promise.all` | All must succeed, fails fast |
| `Promise.allSettled` | Wait for everything, never rejects |
| `Promise.any` | First success wins |
| `Promise.race` | First to finish wins, good or bad |
| Promisify | Wrap a callback function in `new Promise` and resolve/reject inside |

