# What is JS and How it is different from NodeJS

- JavaScript is a programming language used to create interactive and dynamic behavior in applications, especially websites.

- Node.js is a runtime environment that allows JavaScript to run outside the browser.

| Feature                  | JavaScript            | Node.js                         |
| ------------------------ | --------------------- | ------------------------------- |
| What is it?              | Programming Language  | Runtime Environment             |
| Runs where?              | Browser               | Outside browser                 |
| Purpose                  | Client-side scripting | Backend/server-side development |
| Access to OS/File System | No                    | Yes                             |
| DOM Support              | Yes                   | No                              |
| Browser APIs             | Available             | Not available                   |
| File APIs                | Not available         | Available                       |
| Engine                   | Uses browser engine   | Uses V8 engine                  |


# How JS Runs


## 1. In Browser

Modern Browser has these important parts - 

### 1.1. Rendering Engine
- Converts HTML + CSS into pixels on screen
- (Chrome: Blink, Firefox: Gecko)

### 1.2. JavaScript Engine
- Executes JavaScript
- Different Browsers and their JS Engines are - 
    - Chrome → V8
    - Firefox → SpiderMonkey
    - Safari → JavaScriptCore

### 1.3. Browser APIs
- Provided by the browser, not JS
- (DOM, fetch, setTimeout, localStorage, etc.)




## Step by Step working -

### Step 1 - User opens a website
- Browser receives HTML, CSS and JS File from the server.

### Step 2 - HTML parsing starts
- Browser reads HTML top to bottom
- Builds DOM (Document Object Model)
- Browser reads HTML line by line and builds DOM (Document Object Model).
- When browser reaches `<script> tag then HTML parsing pauses JavaScript is executed`.

### Step 3 - Browser finds a `<script>` tag
- HTML parsing pauses
- JavaScript file is sent to JavaScript Engine
(Unless script has defer or async)


### Step 4 - JavaScript Engine creates Execution Context

#### Two phases happen:

🔹 Phase 1: Memory Creation (Hoisting)

- Variables → undefined

- Functions → stored fully

🔹 Phase 2: Code Execution

- Code runs line by line

- Values are assigned

### Step 5 - Call Stack starts executing code

- Each function call goes into Call Stack

- Completed functions are removed

Example:
```
main() → function1() → function2()
```

### Step 6 - Browser APIs handle async code

- When JS sees async code like:
```
setTimeout()
fetch()
addEventListener()
```

- JS sends it to Browser Web APIs
- JS continues execution (does NOT wait)

### Step 7 - Async task moves to Queue

- After completion:
    - setTimeout → Callback Queue
    - Promise → Microtask Queue



### Step 8 - Event Loop checks continuously

Checks:

1. Is Call Stack empty?
2. Are Microtasks waiting?
3. Then Callback Queue?

Moves task to Call Stack

### Step 9 - Async callback executes

- Callback enters Call Stack
- Code runs
- Stack becomes empty again

### Step 10 - Page gets updated

- JS may modify DOM
- Browser repaints / reflows UI

### Final Flow in One Line
```
HTML → DOM
JS → Execution Context → Call Stack
Async → Web APIs → Queues → Event Loop → Call Stack
```

![](./Screenshots/jsBlockDiagram.png)

## Use of Call Stack

- It works like a stack of plates
- Last function in → First function out (LIFO)
- Executes code line by line

## Use of Memory Heap

- It is Big storage area for objects & dynamic data
- JS stores actual object values here
- Stack stores only references

## Use of Web APIs

- Web APIs are features provided by the browser, not by JavaScript itself, that allow JS to:
    - Access browser capabilities
    - Run non-blocking (async) operations

- JavaScript only calls them, the browser executes them.

- JavaScript is: Single-threaded and Blocking by default.

- Without Web APIs :- JS would freeze the UI while waiting for timers, network, or user actions

- Web APIs allow JS to delegate work to the browser.


# 2. NodeJS

- Node.js is a runtime environment that allows JavaScript to run outside the browser, mainly on servers.

- It is Built on V8 JavaScript Engine (same as Chrome)

- It is Single-threaded means one task at a time

- It is Non-blocking & event-driven

- It uses libuv for async operations

- it has its own APIs (File system, HTTP, OS, etc.)

```
JavaScript Code
     ↓
V8 Engine (Call Stack + Heap)
     ↓
Node APIs
     ↓
  libuv
     ↓
Event Loop
     ↓
Callback / Microtask Queue
```

## Execution Steps are - 

### Step 1: Run JS file
- We run the JS file through node like - 
```
node app.js
```
Node.js starts execution.

### Step 2: V8 Engine starts

V8 creates:
- Memory Heap → stores objects
- Call Stack → executes code

### Step 3: Execution Context created

Two phases:

1. Memory creation (hoisting)
2. Code execution (line by line)


### Step 4: Synchronous code runs
```
For Example - 
console.log("Start");
```
- These code goes directly into Call Stack
- Executes code immediately

### Step 5: Async code sent to Node APIs
```
const fs = require("fs");

fs.readFile("a.txt", () => {
  console.log("File read");
});
```

- fs.readFile → Node API
- Uses libuv
- Call stack continues (non-blocking)

### Step 6: Async task handled by libuv

libuv decides:
- OS async task (network, timers)
- Thread pool task (file system, crypto)

### Step 7: Callback enters queue

After async work finishes:

- Promise → Microtask Queue
- I/O / timers → Callback Queue

### Step 8: Event Loop starts

Event loop checks:

1. Call Stack empty?

2. Microtask Queue?

3. Callback Queue?

Moves callback to Call Stack.


### Step 9: Callback executes
```
console.log("File read");
```

Executes → Stack clears → Program continues

### Node.js Event Loop Phases (Advanced)
1. Timers
2. I/O callbacks
3. Idle, prepare
4. Poll
5. Check (setImmediate)
6. Close callbacks


Promises run between phases (microtasks).