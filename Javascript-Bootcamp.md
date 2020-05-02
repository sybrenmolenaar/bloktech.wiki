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

ellipse (100,100,50,50); //calling a function

function setEllipse {
//defining a function
}







