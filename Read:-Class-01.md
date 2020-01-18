# Readings: Node Ecosystem, TDD, CI/CD

Node.js is an open-source and very powerful JavaScript-based platform built on Google Chrome's JavaScript V8 Engine. It is used to develop I/O intensive web applications.

Also, it was written in C, C++, and Javascript, and uses an event loop-driven and non-blocking architecture - this enables Node.js to have very low overhead when it is not running.

## What is Test-Driven Development?

Test-driven development (TDD) is a technique for ensuring that your code does what you think it does. and you can express your intentions twice: once as a test, and once as production code. If the two approaches don’t match, your tests fail, and you’ve caught a bug and it is a great way of catching the majority of programming errors.

## What is NPM?

NPM is a package manager for Node.js packages or modules, it's a program installed on your computer when you install Node.js, NPM creates a folder named "node_modules", where the package will be placed. All packages you install in the future will be placed in this folder, once installed to your node_modules folder, you'll be able to use require() on them just like they were built-ins.

Another important use for npm is dependency management. When you have a node project with a package.json file,<br>
you can run `npm install` from the project root and npm will install all the dependencies listed in the package.json, after running this command you will see a node_modules folder containing all of the project dependencies specified in the package.json for that specific project.











