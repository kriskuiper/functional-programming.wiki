## What is functional programming?
To me functional programming is a way of coding that implies on simplicity and readability. Functional programming uses 'pure' functions (to me that are functions that always keep logic inside the function and) that have a purpose based name, take an input and ALWAYS returns a modified output whereas non-functional programming functions can modify values outside of the function and / or return nothing.

## Input, process, output
A functional piece of code takes an input (using params / arguments), has a process of handling with the input, this is where most of the logic gets written. In the end it returns the output. This would look somewhat like the following:

```js
function getFullName(firstName, lastName) { // Input
  return `${firstName} ${lastName}` // Process and output
}

// We can call it like this:
getFullName('Kris', 'Kuiper')

// Or even do it more fancy when destructuring the first and last name from a user object:
function getFullName({ firstName, lastName }) {
  return `${firstName} ${lastName}`
}

function getAge({ age }) {
  return age
}

// Call them like this:
const exampleUser = {
  firstName: 'Example',
  lastName: 'Example',
  age: 23
}

getFullName(user) // returns Example Example
getAge(user) // returns 23
```

## Pure vs impure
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

## Imperative vs declarative
The difference between imperative and declarative programming is that the former focusses more on writing instructions for HOW a program should work while the latter focusses on WHAT the program should accomplish. Functional programming is a declarative way of writing code, you focus more on what your program should do rather than caring how it should do it:

```js
// Imperative (and impure)
const users = [{ name: 'Kris' }, { name: 'Martijn' }]

function filterUsersByName(name) {
  const filteredUsers = []

  for (let i = 0; i < users.length; i++) {
    const user = users[i]

    if (user.name === name) {
      filteredUsers.push(user)
    }
  }

  return filteredUsers
}

// Declarative and pure
function filterUsersByName(users, name) {
  return users.filter(user => user.name === name)
}
```

The first example focusses more on how the program should work because you're writing instructions like 'loop over the users', 'if you find a user with the same name as the name argument, push that user in filtered users' etc. While in the second example you're just writing it like 'I want the filtered users, thanks function, love you'. You can also see that the second example has a lot less code in it.

## Reducing complexity
As you can see in the above examples, writing your code functional reduces your code's complexity. Since you're focusing more on what your program should do, you're writing your code in a way that another developer (hopefully) can also easily read what your program does, without having to bother how it does it.

## Make code more readable
Choosing good variable and function names is important when you want to write readable code. An example of my own code is that in my `clean-data` function I first used parameters like `newItems`, `rangeKey` while this was not really what the params were standing for. I therefore chose to refactor it and rename `newItems` to `centuries` and `rangeKey` to just `range`.

## My view on functional programming:
I find myself a functional purist almost. I really, really like using the functional programming paradigm when writing my code. I think it makes your code a lot easier to reason about and a lot more readable. If you choose your function names wisely you can just read your code much more like a sentence. (see the currying (a functional programming way of doing things) example in [this code]()). You can read it step by step and don't have to dive into the function(s) to know what it's doing.

To me functional programming also makes your code DRY earlier in the process. When you spot things that you're copying you can just put it in a function and use that function everywhere you need it, that in turn makes your code -again- more readable.

### Over engineering sometimes
I found out that I can overengineer sometimes when writing or refactoring my code in a functional way, hence the [pipe-like function](https://github.com/kriskuiper/functional-programming/blob/master/src/lib/format.js). While in the end it provided a nice pattern, it was a bit overengineering at the time...