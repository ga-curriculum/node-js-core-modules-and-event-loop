# Node.js Core Modules and Event Loop

**Session Time:** 120 minutes

-----

## Table of Contents

1.  The Node.js Runtime & Architecture
2.  Understanding the Event Loop
3.  Working with Core Modules: `fs` and `path`
4.  The Event-Driven Model: `events` Module
5.  Lab: Handling Asynchronous File Operations in Node.js
6.  Wrap-Up and Reflection

-----

## Learning Objectives

Upon completion of this session, participants will be able to:

* **Describe** the single-threaded, non-blocking nature of the Node.js runtime.
* **Analyze** how the Event Loop manages asynchronous operations and callbacks.
* **Utilize** Node.js core modules (`fs`, `path`, `events`) to interact with the file system and operating system.
* **Implement** custom event emitters to handle system state changes.

-----

## Session Breakdown

| Segment | Topic | Duration (minutes) |
| :--- | :--- | :--- |
| **Concept I** | Node.js Architecture & The Event Loop | 40 |
| **Concept II** | Core Modules (`fs`, `path`) & Event Emitters | 35 |
| **Practical Lab** | Lab: Handling Asynchronous File Operations | 45 |
| **Total** | | **120 minutes** |

-----

## 1\. The Node.js Runtime & Architecture

**Learning Objective:** Describe the single-threaded, non-blocking nature of the Node.js runtime.

### What Makes Node.js Different?

Node.js is a runtime environment that allows you to execute JavaScript outside of the browser. Unlike traditional multi-threaded server environments (like Java or PHP), Node.js runs on a **single thread**.

However, Node.js is **non-blocking** and **asynchronous**. This means that when Node.js needs to perform a heavy operation (like reading a file or querying a database), it doesn't stop the rest of the program. Instead, it offloads that task to the system kernel and continues executing the next line of code.



### Synchronous vs. Asynchronous

* **Synchronous (Blocking):** Code executes line-by-line. If one line takes 5 seconds, the entire application halts for 5 seconds.
* **Asynchronous (Non-blocking):** Code initiates a task and provides a "callback" function to run when the task is finished. The program continues running immediately.

**Example:**

```javascript
// Synchronous (Blocking)
const fs = require('fs');
const data = fs.readFileSync('file.txt'); // Program stops here until read is done
console.log(data); 
console.log("This logs after the file is read.");

// Asynchronous (Non-blocking)
fs.readFile('file.txt', (err, data) => {
    if (err) throw err;
    console.log(data); // This runs when the file is ready
});
console.log("This logs BEFORE the file is read.");

```

---

## 2\. Understanding DOM Events and User Interaction

**Learning objective:** Develop scripts that connect DOM events to asynchronous data retrieval and rendering.

Websites become "apps" when they respond to what the user does. This is handled through **Events**.

### What is an Event?

An event is a signal that something has happened. The browser notifies your code, and your code "listens" for these signals to run specific JavaScript functions.

**Common Events:**
* `click`: User clicks a button or element.
* `submit`: User submits a form.
* `input` / `change`: User types in a text box.
* `keydown`: User presses a keyboard key.

### The Event Listener

To react to an event, we use `addEventListener`.

```javascript
const button = document.querySelector("#myButton");

button.addEventListener("click", function(event) {
  console.log("Button was clicked!");
  // Logic to fetch data or update UI goes here
});
````

### Separation of Concerns

It is best practice to keep your JavaScript logic separate from your HTML. Instead of using `onclick="..."` inside your HTML tags, select the element in JavaScript and attach the listener there. This makes the code cleaner and easier to debug.

### DOM Events and the Event Loop

JavaScript is **single-threaded**, meaning it can only do one thing at a time. However, users expect websites to respond to clicks and inputs immediately, even if the browser is busy doing something else. The **Event Loop** is the mechanism that makes this possible.

### How They Work Together

When you attach an event listener to a DOM element (like a button), JavaScript doesn't pause and wait for the click. Instead, it offloads that "waiting" task to the browser (Web APIs) and keeps running the rest of your code.

Here is the step-by-step flow:

1.  **Call Stack (The Main Thread):** Your JavaScript code runs here line-by-line. When it sees `addEventListener`, it registers the event and immediately moves on.
2.  **Web APIs (The Waiting Room):** The browser keeps track of the event listener in the background. It "listens" for the user to click.
3.  **Callback Queue (The Line):** When the user finally clicks the button, the browser takes the function you wrote (the callback) and puts it into the **Callback Queue**. It doesn't run yet!
4.  **The Event Loop (The Traffic Controller):** The Event Loop constantly checks two things:
    * Is the **Call Stack** empty? (Is JavaScript finished with its current work?)
    * Is there something in the **Callback Queue**?
    
    **Crucial Rule:** The Event Loop will *only* move the callback from the Queue to the Stack when the Stack is completely empty.

![Event Loop](./assets/event-loop.png)

### Code Example: Proving the Loop

To understand this relationship, look at the order in which code executes. Even if a timeout is set to 0 milliseconds, it still goes through the Event Loop, placing it *after* synchronous code.

```javascript
console.log("1. Script Start"); // Synchronous: Runs immediately

const button = document.querySelector("button");

button.addEventListener("click", () => {
  console.log("3. Button Clicked!"); // Asynchronous: Waits in Queue
});

// Let's simulate a click programmatically for this example
button.click(); 
// Note: Programmatic clicks usually run synchronously, 
// but user interaction is always asynchronous in the loop.

setTimeout(() => {
  console.log("4. Timeout (Async)"); // Asynchronous: Waits in Queue
}, 0);

console.log("2. Script End"); // Synchronous: Runs immediately
````

**Real-World Implication:**
If you have a heavy operation (like a massive loop) running on the main Call Stack, the Event Loop acts like a closed gate. Even if the user clicks the button 10 times, the `click` callbacks will sit in the Queue waiting for the stack to clear. This is why heavy calculations can make a webpage feel "frozen."

---

## 3. Working with Core Modules: `fs` and `path`

**Learning Objective:** Utilize Node.js core modules to interact with the file system.

Node.js comes with "batteries included"—a set of core modules compiled into the binary. You do not need to install them via npm.

### The `path` Module

Different operating systems use different characters to separate file paths (Windows uses `\`, Mac/Linux use `/`). The `path` module ensures your code runs on any OS.

```javascript
const path = require('path');

// Join paths correctly regardless of OS
const distinctPath = path.join(__dirname, 'data', 'file.txt');
console.log(distinctPath); 

// Get the extension of a file
console.log(path.extname('index.html')); // Output: .html

```

### The `fs` (File System) Module

The `fs` module provides an API for interacting with the file system.

**Common Operations:**

1. **Reading files:** `fs.readFile()`
2. **Writing files:** `fs.writeFile()` (Overwrites file)
3. **Appending files:** `fs.appendFile()` (Adds to end of file)
4. **Deleting files:** `fs.unlink()`

**Pro-Tip:** Always prefer the Asynchronous versions of these methods (without `Sync` at the end) to prevent blocking your server.

---

## 4. The Event-Driven Model: `events` Module

**Learning Objective:** Implement custom event emitters to handle system state changes.

Much of the Node.js core API is built around an idiomatic asynchronous event-driven architecture. Objects called "emitters" emit named events that cause Function objects ("listeners") to be called.

### The `EventEmitter` Class

We use the `events` module to create our own event systems. This observes the **Observer Pattern**.

```javascript
const EventEmitter = require('events');

// 1. Create a class that extends EventEmitter
class Logger extends EventEmitter {
    log(message) {
        console.log(message);
        // 2. Raise an event
        this.emit('messageLogged', { id: 1, url: '[http://example.com](http://example.com)' });
    }
}

const logger = new Logger();

// 3. Register a Listener (must be defined BEFORE emitting)
logger.on('messageLogged', (arg) => {
    console.log('Listener called!', arg);
});

logger.log('Hello World');

```

**Why use this?** It decouples your code. The logic that *detects* an event (like a request coming in) doesn't need to know the details of what happens *after* (like saving to a database or sending an email).

---

## 5. Lab: Handling Asynchronous File Operations in Node.js

**Objective:** Implement asynchronous file operations using the Node.js `fs` and `events` modules.

**Scenario:** You are building a backend for a dashboard system. You need to create a mechanism that logs user activities. Whenever a user performs an action (simulated), the system should trigger an event that writes a timestamped log entry into a file named `activity.log`.

### Setup

1. Create a folder named `event-logger-lab`.
2. Open the folder in VS Code.
3. Create a file named `app.js`.

### Step 1: Import Modules

Require the `fs`, `path`, and `events` modules at the top of your file.

### Step 2: Create the Event Emitter

Create a class or instance of an `EventEmitter`.

### Step 3: Define the Listener

Set up an event listener for an event named `user-login`.

* When this event triggers, it should accept a username.
* It should format a string: `"[Timestamp] User USERNAME logged in\n"`.
* It should **append** this string to a file named `activity.log`.

**Hint:** Use `fs.appendFile` to ensure you don't overwrite previous logs.

### Step 4: Simulate Events

Simulate a few user logins by emitting the `user-login` event multiple times with different usernames.

### Sample Solution Logic (Try not to peek!)

```mermaid
sequenceDiagram
    participant App
    participant Emitter
    participant FileSystem
    
    App->>Emitter: emit('user-login', 'Alice')
    Emitter->>FileSystem: fs.appendFile('activity.log', 'Alice logged in...')
    FileSystem-->>Emitter: Success/Error Callback

```

### Deliverable

Run your script using `node app.js`. You should see a new file `activity.log` generated in your directory containing your log entries.

---

## 6. Wrap-Up and Reflection

**Discussion Questions:**

1. Why is `fs.readFileSync` generally considered "bad practice" in a web server context (like Express), even though it is easier to write?
2. If the Call Stack is busy executing a massive `for` loop that takes 10 seconds, what happens to the events waiting in the Callback Queue?
3. How does the `events` module help us write cleaner, more modular code?

**Resources:**

* [Node.js Docs: The Event Loop](https://nodejs.org/en/docs/guides/event-loop-timers-and-nexttick/)
* [Node.js Docs: File System](https://nodejs.org/api/fs.html)
* [Node.js Docs: Events](https://nodejs.org/api/events.html)