The animation binding expects an object expression:

```js
{ animationName: animationCondition }
```

When the animation condition expression resolved to `true`, the `animationName` function will be called. 
The expected function signature for an animation is as follows:

```js
(element, scope) => Promise
```

Once the returned promise resolves, the animation is considered done.

The animation binding is completely compatible with the [Web Animations API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API)

Examples:

```js
{
    closeAnimation(element) {
        return new Promise((resolve) => {
            element.doSomeCloseAnimationStuff();
        });
    },
    
    get shouldClose() { return this.isClosed && this.wasOpen; }
}
```

```js
{
    closeAnimation(element) {
        const animation = element.animate(...);

        return animation.finished;
    },
    
    get shouldClose() { return this.isClosed && this.wasOpen; }
}
```