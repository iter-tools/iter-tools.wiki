Iterables (objects with a `Symbol.iterator` method) are supported arguments to iter-tools, but iterators (objects with a `next()` method only) are not. This is because you cannot safely determine whether any given `next()` method is implemented in accordance with the [iterator protocol](#https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#The_iterator_protocol). Fortunately the fix is easy because any object can be both an iterable and an iterator, so to fix this error most likely you need to make a change like this:

```js
{
  next() { /* ... */ }
  // add this line:
  [Symbol.iterator]() { return this; }
}
```
Now your iterator is an iterable iterator, which iter-tools can use.

If some code beyond your control is producing iterators that are not also iterables, this is still easy to fix. You can simply write:

```js
{ [Symbol.iterator]() { return iterator } }
```

## Async iterators

The same fixes work for async iterators, but you should use `Symbol.asyncIterator` instead of `Symbol.iterator`. Thus your code will most likely look like this:

```js
{
  async next() { /* ... */ }
  [Symbol.asyncIterator]() { return this; }
}
```