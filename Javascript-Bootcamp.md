# Javascript Bootcamp day 1

## Les 
`function Greetings() {`
`//function scope/ Local scope`
`var henk = "henk" //function scope / local scope`

`if(true) { //block scope, GEEN nieuwe local scope`
 `let henk2 = "henk2" // block scope`
`}`

`console.log(henk); //henk`
`console.log(henk2;`


***


## 
[Fun Fun Function - var, let and const (video)](https://www.youtube.com/watch?v=sjyJBL5fkp8)
Hoisting = het omhoog hijsen van code
variables are always floating to the top
pro = it's forgiving, I works even if your code is a little wrong.
con = because it's forgiving it might not do what you want it to do.

You can use the "use strict" statement to prevent vars from hoisting outside of function scopes.

let uses block scope. Let only works inside the block scope.

Difference between let and const is that you cannot reassign const. 

`"use strict";`
`let x = 1;`
`x = 2`
`console.log(x);`

console is going to be 2. 

`"use strict";`
`const x = 1;`
`x = 2`
`console.log(x);`

console is giving error. 

> "...So whenever you use let just ask yourself: "Am I really changing this variable and do I really need to change it?" If not, use const."
***

## Day 2

## 5.1 Function Basics p5.js Tutorial

P5 = A library of functions, e.g. ellipse, rect., line, fill, stroke, background.  

ellipse (100,100,50,50); //calling a function

function setEllipse {
//defining a function
}

Two fundamental reasons for using functions:
1) Modulairity
2) Reusability (arugments, parameters)

function draw( {
  move(); //calling other functions inside a function
  bounce();
  display();
}

***

## Net Ninja - Modern JavaScript Tutorial #4 - Functions

## Eloquent Javascript Chapter 3

"A return statement determines the value the function returns.When control comes across such a statement, it immediately jumps out of the current function and gives the returned value to the code that called the function. A return keyword without an expression after it will cause the function to return undefined. Functions that don’t have a return statement at all, such as makeNoise, similarly return undefined."

The Call Stack
Because a function has to jump back to the place that caled it when it returns, the computer must remember the context from which the call happend. 
The place where the computer stores this context is the call stack. Every time a function is called, the current context is stored on top of this stack. When a function returns, it removes the top context from the stack and uses that context to continue execution. 
Storing this stack requires space in the comp's memory. When the stack grows to big - comp will fail with a message like "out of stack space" or "too much recursion". 

function chicken() {
  return egg();
}
function egg() {
  return chicken();
}
console.log(chicken() + " came first.");
// → ??

This code asks the comp a really had question which causes an infinite back-and-forth in between two functions. It would be infinite, if the comp would have infinite stack. As it is, we will run out of space, or "blow the stack'.

Closure =





















