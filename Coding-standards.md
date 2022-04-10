<p>I have documented some coding standards below to ensure my code is written well and readable</p>

<ul>
    <li>The opening curly braces of a code block should be on the same line as the opening statement.</li>
</ul>

```
    function someFunction() {
    // code block
    }
```

<strong>avoid</strong>

```
function someFunction()

{

  // code block

}
```

<ul>
    <li>Name your functions</li>
</ul>

```
    function storeUser(){
        // code block
    }
```

<ul>
    <li>Use arrow functions expressions (=>)</li>
</ul>

```
    const function  = () => {
        // code block
    }

```

<ul>
    <li>Prefer const over let. Ditch the var</li>
    <p>Using const means that once a variable is assigned, it cannot be reassigned. Preferring const will help you to not be tempted to use the same variable for different uses, and make your code clearer. If a variable needs to be reassigned, in a for loop, for example, use let to declare it. Another important aspect of let is that a variable declared using it is only available in the block scope in which it was defined. var is function scoped, not block scope, and shouldn’t be used in ES6 now that you have const and let at your disposal.</p>
</ul>

<ul>
    <li>Use Async-Await or promises for async error handling</li>
</ul>

```
    async function executeAsyncTask () {

  try {

    const valueA = await functionA();

    const valueB = await functionB(valueA);

    const valueC = await functionC(valueB);

    return await functionD(valueC);

  }

  catch(err) {

    logger.error(err);

  }

}

```