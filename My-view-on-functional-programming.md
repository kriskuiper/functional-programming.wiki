## What is functional programming?
To me functional programming is a way of coding that implies on simplicity and readability. Functional programming uses 'pure' functions (to me that are functions that always keep logic inside the function and) that have a purpose based name, take an input and ALWAYS returns a modified output whereas non-functional programming functions can modify values outside of the function and / or return nothing.

Functional programming code:
```js
function double(number) {
  return number * 2
}

console.log(double(10)) // 20
```

Non-functional programming code:
```js
let number = 10

function double(number) {
  number = number * 2
}

console.log(number) // 20
```

## My view on functional programming:
I find myself a functional purist almost. I really, really like using the functional programming paradigm when writing my code. I think it makes your code a lot easier to reason about and a lot more readable. If you choose your function names wisely you can just read your code much more like a sentence. (see the currying (a functional programming way of doing things) example in [this code]()). You can read it step by step and don't have to dive into the function(s) to know what it's doing.

To me functional programming also makes your code DRY earlier in the process. When you spot things that you're copying you can just put it in a function and use that function everywhere you need it, that in turn makes your code -again- more readable.