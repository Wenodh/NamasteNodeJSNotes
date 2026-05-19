# Episode 1: Introduction to Node.js

Hey guys! Welcome to the first episode of the **Namaste Node.js** series. I'm so excited to start this journey with you! In this episode, we're going to dive into the basics—what Node.js actually is, where it came from, and how it’s different from the JS we usually write in the browser.

![Title Page](./images/page_001.png)

---

## So... What is Node.js anyway?

There's a lot of confusion out there. Some people think it's a new language, others think it's just another framework. Let's clear that up right now:

> [!IMPORTANT]
> **Node.js is NOT a programming language.**
> **Node.js is NOT a framework.**
> It is a **Runtime Environment** that lets you run JavaScript outside of your web browser.

Node.js provides a platform where JavaScript code can be executed on a server or a local machine, giving it "superpowers" it doesn't have in the browser, such as interacting with the file system or managing network connections directly.

---

## The Birth of Node.js

So, back in 2009, **Ryan Dahl** had this awesome idea: why not run JavaScript on the server?

![Ryan Dahl](./images/page_004.png)

At that time, JS engines only lived inside browsers. Ryan took the **V8 Engine** (that's Google's super-fast JS engine written in C++) and wrapped it in a C++ layer. And boom—Node.js was born!

### The Secret Sauce: V8 + C++

The core of Node.js is the V8 engine, but V8 alone isn't enough to handle server-side tasks. Node.js adds a layer of C++ APIs that provide access to lower-level system resources.

![Node.js Composition](./images/page_008.png)

- **JS Engine (V8):** Parses and executes JavaScript code.
- **C++ (Superpowers):** Provides access to the File System, Networking, and OS internals via the `libuv` library.

---

## Node.js vs. Browser

Even though we use JS in both places, they do different things. Check this out:

| Feature | Browser | Node.js |
| :--- | :--- | :--- |
| **JavaScript Engine** | V8 (Chrome), SpiderMonkey (Firefox), etc. | V8 |
| **Global Object** | `window` | `global` |
| **DOM/BOM Access** | Yes (manipulate UI) | No |
| **File System Access** | No (for security) | Yes (read/write files) |
| **Network Access** | Limited (HTTP/HTTPS) | Full (TCP/UDP, etc.) |

---

## A Quick Trip Down Memory Lane

Node.js has had a wild ride! There was even a big "drama" with a community fork called `io.js`, but it all worked out in the end.

```mermaid
timeline
    title The Evolution of Node.js
    2009 : Ryan Dahl creates Node.js
    2010 : NPM (Node Package Manager) released
    2011 : LinkedIn & Uber adopt Node.js
         : Windows support added via libuv
    2014 : io.js fork (Community-led fork from Joyent)
    2015 : Node.js and io.js merge into the Node.js Foundation
    2019 : OpenJS Foundation is formed (Merging JS Foundation & Node.js Foundation)
```

---

## Key Takeaways

> [!TIP]
> **Why do we even care about Node.js?**
> Because of "JavaScript Everywhere"! You can use the same language for both frontend and backend. It makes life so much easier!

- **Open Source:** It's a team effort by the OpenJS Foundation.
- **V8 Powered:** It uses Google’s beast of an engine.
- **Cross-Platform:** Works on Windows, Mac, Linux—you name it.

---

![Goodbye](./images/page_015.png)

That's it for Episode 1! Hope you guys enjoyed it. Stay tuned for the next one! 🚀
