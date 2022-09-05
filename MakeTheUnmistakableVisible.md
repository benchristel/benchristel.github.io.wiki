Design technique: if there's a concept in your code that has an _unmistakable_ representation, push that representation as high in the dependency tree as it can sensibly go, so it's visible.

For example: `console.log` in JavaScript is pretty unmistakable. Everyone writing JavaScript for the web knows what that does. So which of the following is more explicit?

```js
# option A
const getSchedule = cache(wrapWithLogging(generateSchedule))
```

```js
# option B
const getSchedule = cache(pipe(generateSchedule, tap(console.log)))
``` 