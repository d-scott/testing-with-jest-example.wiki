### Setup:
Following on from the callback examples, we've already got fake timers set up. 

### Promise:
Add a new method to `Person.js`:
```javascript
promiseYoullTellMeWhenYouGetHome() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve('I\'m home');
        }, 1000);
    });
}
```
All this does is returns a Promise that resolves after 1000 ms.

Let's add a test for that:
```javascript
describe('promiseYoullTellMeWhenYouGetHome', () => {

    it('should eventually resolve the Promise', () => {
        expect.assertions(1);
        const promise = instance.promiseYoullTellMeWhenYouGetHome();
        jest.runAllTimers();
        return expect(promise).resolves.toEqual('I\'m home');
    });

});
```
If that looks a bit complicated, that's because it probably is. Unfortunately, because we're using `setTimeout` along with fake timers, we have to jump through a few hoops that would most likely be unnecessary when testing real world async code. For example, this is what we'd normally do to test a Promise:
```javascript
it('should eventually resolve the Promise', () => {
    expect.assertions(1);
    return expect(instance.promiseYoullTellMeWhenYouGetHome()).resolves.toEqual('I\'m home');
});
```