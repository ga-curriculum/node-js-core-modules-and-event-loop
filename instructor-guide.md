# Instructor Guide: Node.js Core Modules and Event Loop

## Module Overview
In this module, learners analyze how Node.js manages asynchronous operations through its event loop, streams, and core modules. This session is pivotal for understanding the non-blocking, event-driven nature of Node.js that allows it to handle thousands of concurrent connections efficiently on a single thread.

## Learning Objectives
By the end of this session, students will be able to:
* **Describe** and utilize Node.js core modules (such as `fs`, `path`, and `os`).
* **Explain** the Node.js event-driven programming model and the event loop mechanism.
* **Implement** asynchronous file operations using the `fs` and `events` modules.

## Session Pacing Guide (120 Minutes total)

| Duration | Segment | Instructor Action |
| :--- | :--- | :--- |
| **30 min** | **The Event Loop & Asynchrony** | Explain the single-threaded nature of Node.js. Contrast blocking vs. non-blocking code. |
| **30 min** | **Core Modules Overview** | Live demo of the `fs` (File System) and `path` modules. Show synchronous vs. asynchronous methods. |
| **15 min** | **Event Emitters** | Demonstrate the `events` module. Show how to create, emit, and listen for custom events. |
| **45 min** | **Lab: Async File Operations** | Facilitate the lab where students implement asynchronous processing using core modules. |

---

## Delivery Notes & Teaching Tips

### 1. The Event Loop
* **The "Single Thread" Concept**: Clarify that while JavaScript is single-threaded, the Node.js runtime utilizes libuv to handle heavy lifting (like I/O) in the background.
* **Non-Blocking Logic**: Use the analogy of a fast-food counter. One person takes orders (the single thread), while several cooks in the back prepare the food (the worker pool). The order-taker doesn't stop taking orders just because a burger is cooking.


### 2. Core Modules (fs, path, os)
* **The `fs` Module**: This is usually the students' first time interacting with the computer's actual files via code. Emphasize using the `promises` API (`fs/promises`) over legacy callbacks for cleaner code.
* **Path Resolution**: Show why `path.join()` is superior to manual string concatenation, especially when considering cross-platform compatibility (Windows `\` vs. Linux `/`).

### 3. Asynchronous Patterns
* **Callback Hell vs. Promises**: Briefly show a "pyramid of doom" callback and then refactor it using `async/await`. This helps students appreciate why modern Node.js development favors Promises.
* **Concept Check**: Ask: "If I run a loop that takes 10 seconds to finish, can my server respond to other requests during that time?" Use this to reinforce that the event loop can be "blocked" by heavy computation.

---

## Lab Guide: Node.js Core Modules & Events
**Lab Objective:** Implement asynchronous file operations and event-driven logic using Node.js core modules.

### Setup
* **Tools required**: Node.js, VS Code, and Postman (optional for testing responses).

### Lab Steps
1.  **File Reading**: Use `fs.readFile` (asynchronous) to read data from a text file and log it to the console.
2.  **Path Manipulation**: Use the `path` module to dynamically construct file paths that work on any operating system.
3.  **Event Emitter**: Create a custom class that extends `EventEmitter`. Emit a 'dataProcessed' event once a file has been successfully read and parsed.
4.  **Error Handling**: Wrap asynchronous calls in `try/catch` blocks to manage potential file-not-found errors gracefully.

### Common Student Issues & Solutions
* **Issue**: "The code logs 'undefined' before the file is finished reading."
    * *Solution*: Explain the nature of asynchronous execution. The log happened before the callback or promise resolved.
* **Issue**: Mixing `require` and `import` syntax.
    * *Solution*: Remind students to stick to the module system defined in their `package.json` (`commonjs` vs `module`).
* **Issue**: Forgetting to call `.on()` before `.emit()`.
    * *Solution*: Explain that listeners must be registered before the event is fired, otherwise the event is missed.

---

## Resources for the Instructor
* **Reference**: [Node.js Documentation: Event Loop](https://nodejs.org/en/docs/guides/event-loop-timers-and-nexttick/)
* **Reference**: [Node.js File System API](https://nodejs.org/api/fs.html)
* **AI Prompt Bank**:
    * *"Explain how the Node.js event loop handles a database query versus a simple math calculation."*
    * *"Provide an example of using the 'stream' module to read a very large file without crashing the server."*

Would you like me to generate the **Student Lab Instructions** for the `fs` and `events` modules, or shall we move on to **Building with Express.js**?