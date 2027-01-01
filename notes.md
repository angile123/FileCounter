### How to initialize a typescript project

Since typescript compiler is downloaded globaly, we dont need to install it. We simply need to install the node types for our porject which is

```command
npm i @types/node
```

### How to initialize Git project

```command
git init
```

### Promises

JavaScript is a single thread language. This mean that there is a long running process that executes our code. Since JavaScript can only use one process at a time we can only do one thing at a time. We cant run things simultaneously. If our main thread is stuck doing something, we cant do anything else and this is a problem because the thread is in charge of handling everything from events, managing network request, updating UI and the list goes on.

This relates to promises because promises can take time, and if our promises ran on the main thread we will be stuck and our app will sort of freeze / wait until this promise is done. This is a bad thing, for eaxmple, if a promise blocks the thread it can make our entire app UI unresponsive, this is because some UI can trigger our javascript and cause bugs. so the creators of javascript created a way so it doesnt block the thread.

#### Callbacks

In JavaScript there is a built in function called `setTimeout()`. This function takes in two arguments, those being a function that it will run in the future, and a time our app should wait until we should run that function. In the mean time, while our app keeps track of this timer, our app can go about its day and do something else until that function is ready to execute.

The function being passed in to `setTimeout()` function is called a `callback`.

The function `setTimeout()` is called a asynchronous function. Asynchronous functions do not block the thread. One of the big downsides of `asynchronous` code is that it will not run in a linear order.

```js
console.log("1. Before the setTimeout");

setTimeout(() => {
  console.log("3. During the setTimeout");
}, 2000);

console.log("3. After the setTimeout");
```

In this code, it print the following:

```command
1. Before the setTimeout
3. After the setTimeout
2. During the setTimeout
```

Remember, the whole idea of a callback function is that it is scheduled to be called a later point. So our main thread does'nt sit around and wait, we want our app to keep running.

If we simplyify whats going on internally, javascript reads the code below like the follwoing

```note
 1. Log ( 1. Before the setTimeout )
 2. Register a timeout
 3. Log ( 3. After the setTimeout )
 4. Log ( 2. During the setTimeout )
```

In step two, `setTimeout()` function registers the callback, happens really fast and once its done our thread moves on with the rest of the program.

Callbacks are used everywhere. An example of this in our event handlers.

```js
window.addEventListener("pointermove", (event) => {
  const container = document.querySelector("#data");

  container.innerText = `${event.clientX} • ${event.clientY}`;
});
``;
```

So callbacks are basiaclly, hey let me know when xxx happens our javascript thread will circleback and run our callback.

Here `addEventListener()` is not a async function but we are telling our app with this function that, hey when this event happens, circle back and fire our callback function. Similar to our timer, circle back when 2 seconds pass and fire our callback.

If we wanted to create a 3 second countdown we can do the following

```js
setTimeout(() => {
  console.log(1);
  setTimeout(() => {
    console.log(2);
    setTimeout(() => {
      console.log(3);
    }, 1000);
  }, 1000);
}, 1000);
```

In this code, our `setTimeout()` callback functions have their own `setTimeout()` with its own callback function. This pattern of nesting callbacks inside other callbacks is called callback hell and is bad thing to write.

Promise we developed to solve some of the problems of callback hell.

> Hello im checking Promise we developed to solve some of the problems of callback hell.

asdasd
