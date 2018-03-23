### Setup:
Following on from the callback examples, we've already got fake timers set up. 

### Promise resolve:
Add a new method to `Person.js`:
```javascript
promiseMe() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve('Promise resolved');
        }, 1000);
    });
}
```
All this does is returns a Promise that resolves after 1000 ms.

Let's add a test for that:
```javascript
describe('promiseMe', () => {

    it('should eventually resolve the Promise', () => {
        expect.assertions(1);
        const promise = instance.promiseMe();
        jest.runAllTimers();
        return expect(promise).resolves.toEqual('Promise resolved');
    });

});
```
If that looks a bit complicated, that's because it probably is. Unfortunately, because we're using `setTimeout` along with fake timers, we have to jump through a few hoops that would most likely be unnecessary when testing real world async code. For example, this is what we'd normally do to test a Promise:
```javascript
it('should eventually resolve the Promise', () => {
    expect.assertions(1);
    return expect(instance.promiseMe()).resolves.toEqual('Promise resolved');
});
```
We can't do that with our example because you don't have the opportunity to call `jest.runAllTimers()` before running the expectation! Instead we have to store the Promise and then call `runAllTimers` - this resolves the Promise before the expectation is run.

### Promise reject:
How do we test a Promise rejection? Let's go back and adapt our `promiseMe` method:
```javascript
promiseMe(shouldReject) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (shouldReject) {
                reject('Promise rejected');
            }
            resolve('Promise resolved');
        }, 1000);
    });
}
```
Super simple, all we've done is add a `shouldReject` argument to the method definition, which if `true` will reject the Promise.
Now add another test to our `promiseMe` describe block in `Person.test.js`:
```javascript
it('should eventually reject the Promise', () => {
    expect.assertions(1);
    const promise = instance.promiseMe(true);
    jest.runAllTimers();
    return expect(promise).rejects.toEqual('Promise rejected');
});
```
And that's it. Run your tests again - you should still have 100% coverage ;)