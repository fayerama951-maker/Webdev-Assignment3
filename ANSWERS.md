
# Assignment 3: Node.js and npm

## Node.js

1. What is Node.js? Is it a language, a framework, or something else?
Node.js is not a programming language or a web framework; it is a runtime environment that lets you run JavaScript outside a web browser. You use it to run JavaScript on servers, build tools, or scripts on your computer.

2. What is V8 and why does Node.js use it?
V8 is the engine made by Google that turns JavaScript code into machine code so a computer can run it fast. Node.js uses V8 to run JavaScript quickly outside the browser while adding Node features like file access and networking.

3. What does "non-blocking I/O" mean? How can one Node.js process handle thousands of requests?
Non-blocking I/O means starting a slow task, like reading a file or asking a database for data, without freezing the rest of the program while waiting. Node.js uses an event loop and background workers to hand off waiting tasks and move to other requests, so one process can handle many users at once.

## Node.js and the browser

4. Give two things you can use in the browser but not in Node.js, and two things you can use in Node.js but not in the browser.
In the browser you can use `document` (to change webpage elements) and `window` (the browser window object), which do not exist in Node.js. In Node.js you can use `fs` (to read or write files on the computer) and `process` (to check info about the running Node program), which browsers block.

5. Why can a Node.js developer use the newest JavaScript features, when a front-end developer often can't?
In Node.js, you choose the exact Node version on your machine or server, so newer features work as soon as you update Node. On the front end, visitors may use older browsers that do not support new features yet, so developers often convert code to older syntax first.

## npm

6. What does `npm install` do in a folder that has a `package.json`? Where do the packages go?

Running `npm install` reads `package.json` and installs all the packages listed there. Those packages are saved inside the `node_modules` folder.

7. What is the difference between `dependencies` and `devDependencies`? Which flag adds a package to each one?
`dependencies` are packages your app needs when it actually runs, while `devDependencies` are tools only used while building, testing, or developing. `npm install <pkg>` (or `--save`) adds to `dependencies`, and `npm install --save-dev <pkg>` (or `-D`) adds to `devDependencies`.

8. What is an npm script? Write the `package.json` lines for a script called `dev` and the command to run it.
An npm script is a short command name you define in `package.json` so you do not have to type a long command every time.
```json
"scripts": {
  "dev": "node src/server.js"
}