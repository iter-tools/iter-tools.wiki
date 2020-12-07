There are two basic kinds of iterables that you need to be aware of: stateful and stateless. The more common kind is stateless iterables. An array is an example of a stateless iterable. A generator is an example of a stateful iterable. The difference is in what happens when you get more than one iterator from the iterable. In a stateless iterable both iterators can be advanced independently -- neither affecting the other. With a stateful iterable you will only ever really have one iterator (i.e. because the `Symbol.iterator` method is implemented as `return this`), and so if the iterator is used in more than one place the usages will interact with each other, which is almost always an unintended error:

```js
function * generate() {
  yield 1;
  yield 2;
  yield 2;
}
const generator = generate();
const [...numbers] = generator; // [1, 2, 3]
const [...numbersAgain] = generator; // []
```

Oops! As you can see, the iterable is empty where we thought it should be full. You must be careful to avoid creating this situation. In general it's easy enough to remedy, so long as you know how to create another iterator. In the above example we just need to call `generate()` again. iter-tools methods return stateless iterables, but are implemented with generator methods which return stateful iterables. So inside the library a version of this trick is happening:

```js
{
  [Symbol.iterator]() {
    return generate();
  }
}
```

Of course it's a little more complex internally since the original arguments need to be stored so that they can be provided to the generator method again, but all that is handled for you.

One last you should notice about this trick though: The conversion from a stateful iterable to a stateless one is only one level deep. That is to say while `iterable[Symbol.iterator]()` is stateless `iterable[Symbol.iterator]()[Symbol.iterator]()` is stateful. You will probably not write this intentionally, but it is possible to write it by accident. Be careful!

