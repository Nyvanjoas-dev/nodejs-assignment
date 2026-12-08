# Assignment 3: Node.js and npm — Answers

## Node.js

**1. What is Node.js? Is it a language, a framework, or something else?**

Node.js is an open-source, cross-platform JavaScript runtime environment — neither a language nor a framework. It runs JavaScript outside the browser, which is what lets you build server-side applications with it.

**2. What is V8 and why does Node.js use it?**

V8 is the JavaScript engine that is the core of Google Chrome. Node.js runs V8 outside the browser, and that is what makes Node.js very performant.

**3. What does "non-blocking I/O" mean? How can one Node.js process handle thousands of requests?**

When Node.js performs an I/O operation — reading from the network, a database, or the filesystem — it does not block the thread and waste CPU cycles waiting; it resumes the operation once the response comes back. Because no thread sits idle waiting, one process needs no thread per request and can serve thousands of concurrent connections without the burden of managing thread concurrency.

## Node.js and the browser

**4. Give two things you can use in the browser but not in Node.js, and two things you can use in Node.js but not in the browser.**

- In the browser but not in Node.js: the DOM, and other Web Platform APIs such as Cookies — Node.js has no `document` or `window` objects.
- In Node.js but not in the browser: the built-in module APIs such as filesystem access, and the CommonJS `require()` system, since browsers are limited to `import`.

**5. Why can a Node.js developer use the newest JavaScript features, when a front-end developer often can't?**

In Node.js you control the environment: you choose which Node.js version you run, so you can use every ECMAScript feature that version supports. Front-end developers cannot choose the browsers their visitors use, and because browsers upgrade slowly they are often stuck on older JavaScript releases (or transpiling with a tool like Babel).

## npm

**6. What does `npm install` do in a folder that has a `package.json`? Where do the packages go?**

In a folder that has a `package.json`, `npm install` installs everything the project needs. The packages go into the `node_modules` folder, which npm creates if it does not exist already.

**7. What is the difference between `dependencies` and `devDependencies`? Which flag adds a package to each one?**

`dependencies` are the packages that ship with your app in production, while `devDependencies` are development tools such as a testing library. A plain `npm install <package-name>` adds the entry to `dependencies`, and `--save-dev` (shorthand `-D`) adds it to `devDependencies`.

**8. What is an npm script? Write the `package.json` lines for a script called `dev` and the command to run it.**

An npm script is a named command declared in the `scripts` field of `package.json`, so a long command that is easy to mistype can be run by a short name. The `package.json` lines:

```json
{
  "scripts": {
    "dev": "webpack --progress --colors --config webpack.conf.js"
  }
}
```

The command to run it:

```bash
npm run dev
```

**9. What does `^1.4.2` mean in `package.json`? And `~1.4.2`?**

`^1.4.2` accepts minor releases, so npm may install any `1.x` version of at least 1.4.2. `~1.4.2` accepts only patch releases, so npm stays within `1.4.x` at 1.4.2 or higher.

**10. What is `package-lock.json` for? Should you commit it? Should you commit `node_modules/`?**

`package-lock.json` is generated automatically whenever npm changes `package.json` or the `node_modules` tree, and it records the exact dependency tree so that later installs reproduce it identically, no matter what intermediate dependency updates happen. The npm docs say this file is intended to be committed to source repositories, because it keeps teammates and CI on exactly the same dependencies and makes tree changes visible in version-control diffs. The page never tells you to commit `node_modules/` — its stated benefit is letting you restore earlier states of `node_modules` "without having to commit the directory itself", so you commit the lockfile and let `npm install` rebuild `node_modules/`.

## CommonJS and ES Modules

**11. Write the same export and import in CommonJS and in ESM.**

The same function, exported and imported with CommonJS:

```js
// addTwo.js (CommonJS)
function addTwo(num) {
  return num + 2;
}
module.exports = { addTwo };

// main.js (CommonJS)
const { addTwo } = require('./addTwo.js');
```

The same function, exported and imported with ESM:

```js
// addTwo.mjs (ESM)
export function addTwo(num) {
  return num + 2;
}

// main.mjs (ESM)
import { addTwo } from './addTwo.mjs';
```

**12. Give two ways to make Node.js treat a file as an ES module.**

Two ways: add `"type": "module"` to `package.json`, which makes all `.js` files in the project ES modules, or rename the file with the `.mjs` extension so that single file is treated as an ES module.

```json
{
  "type": "module"
}
```

**13. Give two differences between CommonJS and ESM, apart from the syntax.**

- Loading and execution: CommonJS is synchronous and blocking, while ESM loads asynchronously — which is also why `import` must appear at the top level of a file.
- Top-level `await`: ESM supports `await` outside an async function (since Node.js v14.8.0), and CommonJS does not.

**14. Which one should you use in a new project, and why?**

Use ESM in a new project. The Betterstack page says it is the better choice because it is more flexible, aligns with modern JavaScript standards, and ensures better compatibility for the future.

## Sources

- [Introduction to Node.js](https://nodejs.org/learn/getting-started/introduction-to-nodejs) — questions 1–3
- [Differences between Node.js and the Browser](https://nodejs.org/learn/getting-started/differences-between-nodejs-and-the-browser) — questions 4–5
- [An introduction to the npm package manager](https://nodejs.org/learn/getting-started/an-introduction-to-the-npm-package-manager) — questions 6–8
- [About semantic versioning](https://docs.npmjs.com/about-semantic-versioning) — question 9
- [package-lock.json](https://docs.npmjs.com/cli/v12/configuring-npm/package-lock-json) — question 10
- [CommonJS vs. ES Modules](https://betterstack.com/community/guides/scaling-nodejs/commonjs-vs-esm) — questions 11–14
