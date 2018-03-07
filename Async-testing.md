### Callback:
Add a new method to `Person.js`:
```javascript
callMeWhenYouGetHome(cb) {
    setTimeout(() => {
        cb('I\'m home');
    }, 1000);
}
```
All this does is sets a timeout within which we call our callback.

Before we add a test for this we're going to setup Jest to use fake timers, so the tests don't have to wait for the specified time to elapse ([MORE INFO HERE](dd)). Add these Jest lifecycle methods to the top of your `Person` test file just before the line `let instance = new Person();`:
```javascript
beforeAll(() => {
    jest.useFakeTimers();
});

afterAll(() => {
    jest.clearAllTimers();
});
```

Now add a test for `callMeWhenYouGetHome`:
```javascript
describe('callMeWhenYouGetHome', () => {

    it('should eventually call the callback', () => {
        const cb = jest.fn();
        instance.callMeWhenYouGetHome(cb);
        jest.runAllTimers();
        expect(cb).toBeCalled();
        expect(cb).toBeCalledWith('I\'m home');
    });

});
```