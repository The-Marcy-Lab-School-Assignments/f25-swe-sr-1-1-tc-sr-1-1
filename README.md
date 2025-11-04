# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

1. According to MDN, a function are lines of codes store which can be activate with a single command this is made so you can reuse said codes without needing to edit anything.
2. You can think of a function like a multi purpose cooker which you can cook different foods by changing which mode you want to cook your food with.
3.    

Check out this example:

```js
const multiCooker = (cook,type) => {
    // 1. first we make an arrow function
    // 2. in the function the parameter are what we're cookinng and what cooking mode we're using
  const mode = ['Air Fry', 'Bake','Pressure Cook', 'Steam','Broil','Slow Cook']
if (typeof type === 'number'){
  return `I'm gonna cook ${cook} on the ${mode[type - 1]} setting.`
  // 3. This code block is here allow us to chose what cooking mode we're gonna use as long as type is a number
  // 4. once we're done with our code, we'll give the output in a return statement
}
}

console.log(multiCooker('chicken',1))
```

1. An arrow function is a shorter and faster way of making a function.
2. Parameter are the variable that are passed in.to the function when it is called.
3. Code block is the lines of code in a function.
4. The return statement is what the function output.