## Introduction to Node.js

Node.js is an open-source and cross-platform javascript runtime environment. It is a popular tool for almost any kind of project. Runs V8 Javascript engine outside of the browser. 

* Implements new ECMAScript standards without problems. 

* You've got access to A Vast Number of Libraries using npm. 

## Differences between Node.js and the browser

Both the browser and Node.js use Javascript as their programming language, but there are some things that make the experience of using both radically different. 
* With Node.js you can program everything in the same language.
* In Node.js, because you don't use a browser, you'r not interacting with the DOM, or other Web Platform APIs like Cookies. You don't have the document, window and all the oter objects that are provided by the browser. 
* In Node.js you can control the version of Node.js you are running your application on. You can write all the modern ES6 till ES9 that your Node version supports.
* Another difference is that Node.js uses the CommonJS module system, while in the browser we are starting to see the ES Modules standard being implemented.

## The V8 JavaScript Engine
V8 is the name of the JavaScript engine that powers Google Chrome. It's the thing that takes our JavaScript and executes it while browsing with Chrome.

There are other engines too including:
* SpiderMonkey (Firefox)
* JavaScriptCore (also called Nitro, Safari)
* Chakra (Microsoft Edge)

V8 is written in C++

JavaScript is generally considered an interpreted language, but modern JavaScript engines no longer just interpret JavaScript, they compile it.

## Dev.to - JavaScript Visualized: The JavaScript Engine

How can a machine actually understand the code you've written? 

The HTML parser encounters a script tag with a source. Code from this source gets loaded from either the network, cache, or installer service worker. The response is the requested script as a stream of bytes, which the byte stream decoder takes care of! Byte stream decoder decodes the stream of bites as it's being dowloaded. 

The byte stream decoder decodes the bytes into tokens. The tokens are sent to the parser. 

Engine uses 2 parsers: the pre-parser and the parser. To reduce time it takes to load up the site -> engine tries to avoid parsing code that's not necessary right away. 
* Pre-parser handles code for later on
* Parser handles the important stuff first. 

The parser creates nodes based on the tokens it receives from the byte stream decoder. With these nodes, it creates an Abstract Syntax Tree, or AST. 🌳!
[AST](https://res.cloudinary.com/practicaldev/image/fetch/s--6IHw1BUH--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_66%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/sgr7ih6t7zm2ek28rtg6.gif)

The interpreter walks trough the AST, and generates byte code based on the info that the AST contain.![GIF](https://res.cloudinary.com/practicaldev/image/fetch/s--HlXdsZRx--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_66%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/i5f0vmcjnkhireehicyn.gif)

To make it all move faster, the byte code together with the generated type feedback is sent to an optimizing compiler. ![GIF](https://res.cloudinary.com/practicaldev/image/fetch/s--gsKbgaq7--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_66%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/ongt4qftovd82sp2vihk.gif)

In order to reduce the time it takes to interpret the code, optimized machine code only handles the cases the engine has seen before while running the bytecode. 

# Class
app.get('/',callback)



