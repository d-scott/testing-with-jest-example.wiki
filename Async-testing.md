### Setup:
Before we add any tests for async behaviour we're going to setup Jest to use fake timers, so the tests don't have to wait for an arbitrary amount of time to elapse before completing ([MORE INFO HERE](https://facebook.github.io/jest/docs/en/timer-mocks.html)). Add these Jest lifecycle methods to the top of your `Person` test file just before the line `let instance = new Person();`:
```javascript
beforeAll(() => {
    jest.useFakeTimers();
});

afterAll(() => {
    jest.clearAllTimers();
});
```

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
All we've done is force the timeout that is created in `Person.callMeWhenYouGetHome` to complete instantly via a call to `jest.runAllTimers()`.

If you _did_ want to test without faking the timers then you would obviously not call `jest.useFakeTimers` and utilise the `done` method similar to other testing frameworks:
```javascript
it('should eventually call the callback', done => {
    const cb = jest.fn(() => {
        expect(true);
        done();
    });
    instance.callMeWhenYouGetHome(cb);
});
```