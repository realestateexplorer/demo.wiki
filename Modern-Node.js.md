This guide covers the core concepts of Node.js, emphasizing its asynchronous nature and modern features as of 2025.

---

### 1. The Event Loop
The Event Loop is the "heart" of Node.js. It allows Node.js to perform non-blocking I/O operations—despite JavaScript being single-threaded—by offloading operations to the system kernel whenever possible. When an operation completes, the kernel tells Node.js so that the appropriate callback can be executed.

The loop moves through different phases: timers (setTimeout), I/O callbacks, and "check" (setImmediate). By managing these phases, Node.js can handle thousands of concurrent connections without the overhead of creating a new thread for every request, which is how traditional servers like Apache function.

```javascript
console.log('Start');

setTimeout(() => {
  console.log('Timer 1 (0ms)');
}, 0);

setImmediate(() => {
  console.log('Immediate (Check phase)');
});

process.nextTick(() => console.log('Next Tick (Microtask)'));

console.log('End');
// Output Order: Start, End, Next Tick, Timer 1, Immediate
```

---

### 2. Module System (ESM vs. CommonJS)
Node.js originally used **CommonJS** (`require`), but modern Node.js defaults to **ECMAScript Modules (ESM)** (`import/export`). This shift aligns Node.js with browser standards, allowing developers to share code between the frontend and backend more easily.

ESM is asynchronous by nature and supports "top-level await," meaning you can use the `await` keyword outside of an async function at the root of your file. Using `.mjs` extensions or setting `"type": "module"` in your `package.json` enables this modern syntax, which is now the industry standard.

```javascript
// math.js (ESM)
export const add = (a, b) => a + b;

// main.js
import { add } from './math.js';
console.log(add(5, 5));
```

---

### 3. File System (fs module)
The `fs` module provides an API for interacting with the file system. It allows you to read, write, delete, and rename files. While it offers synchronous methods (which block the thread), the modern approach is to use the **Promises API**, which works seamlessly with `async/await`.

By using the promise-based `fs`, you ensure that your application remains responsive while waiting for the disk to finish reading or writing data. This prevents "callback hell" and makes error handling much cleaner using standard `try/catch` blocks.

```javascript
import fs from 'node:fs/promises';

async function manageFile() {
  try {
    await fs.writeFile('test.txt', 'Hello Node.js!');
    const data = await fs.readFile('test.txt', 'utf-8');
    console.log(data);
  } catch (err) {
    console.error('File Error:', err);
  }
}
manageFile();
```

---

### 4. Streams
Streams are a way to handle data in chunks rather than loading the entire content into memory (RAM). For example, if you are reading a 4GB file on a machine with 2GB of RAM, a standard `readFile` would crash the app, but a **Stream** would process it piece-by-piece.

There are four types of streams: Readable, Writable, Duplex (both), and Transform. Piping streams together (e.g., reading a file and sending it directly to an HTTP response) is highly efficient because data starts flowing to the destination as soon as the first chunk is read.

```javascript
import fs from 'node:fs';

const reader = fs.createReadStream('large_video.mp4');
const writer = fs.createWriteStream('copy_video.mp4');

// Pipe the data from source to destination
reader.pipe(writer);

writer.on('finish', () => console.log('Streaming finished!'));
```

---

### 5. EventEmitter
The `EventEmitter` class is the foundation of Node.js’s event-driven architecture. Many built-in modules (like HTTP and Streams) inherit from it. It allows you to create custom events that different parts of your application can "listen" to and react to.

This pattern is essential for decoupling code. Instead of one function calling another directly, a component can simply "emit" an event (like `order_placed`), and any number of listeners can independently handle that event (e.g., one to send an email, another to update the database).

```javascript
import { EventEmitter } from 'node:events';

const myEmitter = new EventEmitter();

// Listener
myEmitter.on('greet', (name) => {
  console.log(`Hello, ${name}!`);
});

// Trigger
myEmitter.emit('greet', 'Alice');
```

---

### 6. Buffers
A **Buffer** is a global object in Node.js used to handle raw binary data. While JavaScript is great at handling strings, it historically struggled with binary data from TCP streams or files. Buffers provide a way to store and manipulate sequences of bytes outside the V8 heap.

Buffers are fixed-size chunks of memory. They are used whenever you deal with images, compressed files, or data being sent over a network. When you read a file without specifying an encoding (like 'utf-8'), Node.js returns the raw Buffer.

```javascript
// Create a buffer from a string
const buf = Buffer.from('Node.js', 'utf-8');

console.log(buf);        // <Buffer 4e 6f 64 65 2e 6a 73> (Hex data)
console.log(buf.toJSON()); // { type: 'Buffer', data: [ 78, 111, 100, 101, 46, 106, 115 ] }
console.log(buf.toString()); // Node.js
```

---

### 7. Global Object (Process)
The `process` object is a global instance that provides information about the currently running Node.js process. It is used to access environment variables (`process.env`), command-line arguments (`process.argv`), and to manually terminate the application (`process.exit`).

Environment variables are particularly important for security, as they allow you to store API keys and database credentials outside of the source code. The `process` object also allows you to listen for system signals like `SIGINT` (when a user presses Ctrl+C) to perform a graceful shutdown.

```javascript
// Accessing environment variables
const dbUrl = process.env.DATABASE_URL || 'localhost:5432';

// Accessing CLI arguments (node app.js --port=3000)
const args = process.argv.slice(2);

console.log(`Process ID: ${process.pid}`);
```

---

### 8. Worker Threads
Node.js is single-threaded, which means a heavy mathematical calculation (like image processing or data encryption) can "block" the Event Loop, making the server unresponsive for all users. **Worker Threads** solve this by allowing you to run JavaScript in parallel on separate threads.

Unlike "Child Processes," Worker Threads share memory using `ArrayBuffer` instances, making them more efficient for data-intensive tasks. They should only be used for CPU-bound tasks; I/O-bound tasks (like database queries) should still be handled via the standard asynchronous Event Loop.

```javascript
import { Worker, isMainThread, parentPort } from 'node:worker_threads';

if (isMainThread) {
  const worker = new Worker(new URL(import.meta.url));
  worker.on('message', (msg) => console.log('Result:', msg));
} else {
  // Heavy computation here
  let count = 0;
  for (let i = 0; i < 1e9; i++) count++;
  parentPort.postMessage(count);
}
```

---

### 9. HTTP / Native Fetch
Node.js has a built-in `http` module for creating servers, but in recent versions (v18+), it also includes a native implementation of the **Fetch API**. This allows Node.js to make network requests using the same syntax as the browser, eliminating the need for third-party libraries like `axios` for simple tasks.

The `http.createServer` method is the low-level foundation for frameworks like Express. It gives you raw access to the request object (headers, URL, method) and the response object, which you use to stream data back to the client.

```javascript
import http from 'node:http';

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ status: 'Online' }));
});

server.listen(3000, () => console.log('Server on port 3000'));

// Using native Fetch (available globally)
const response = await fetch('http://localhost:3000');
const data = await response.json();
console.log(data);
```