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
callMe(cb) {
    setTimeout(() => {
        cb('Callback');
    }, 1000);
}
```
All this does is sets a timeout within which we call our callback.

Now add a test for `callMe`. We're going to make use of Jest's mocking abilities here by using the built in `jest.fn()` method ([MORE INFO HERE](https://facebook.github.io/jest/docs/en/mock-functions.html)) to generate our callback:
```javascript
describe('callMe', () => {

    it('should eventually call the callback', () => {
        const cb = jest.fn();
        instance.callMe(cb);
        jest.runAllTimers();
        expect(cb).toBeCalled();
        expect(cb).toBeCalledWith('Callback');
    });

});
```
All we've done is force the timeout that is created in `Person.callMe` to complete instantly via a call to `jest.runAllTimers()`.

If you _did_ want to test without faking the timers then you would obviously not call `jest.useFakeTimers` and utilise the `done` method similar to other testing frameworks:
```javascript
it('should eventually call the callback', done => {
    const cb = jest.fn(() => {
        expect(true);
        done();
    });
    instance.callMe(cb);
});
```

### Listener:
The same method will obviously work for listeners too if you were testing a class that emitted events. Let's see what that might look like for clarity. Modify `Person` so it extends `EventEmitter`:
```javascript
...
import {EventEmitter} from 'events';

class Person extends EventEmitter {
...
```
And add a `notifyMe` method that will trigger an event on a timeout:
```javascript
notifyMe() {
    setTimeout(() => {
        this.emit('Event');
    }, 1000);
}
```

Now add a test:
```javascript
describe('notifyMe', () => {

    it('should eventually call the listener', () => {
        const cb = jest.fn();
        instance.on('Event', cb);
        instance.notifyMe();
        jest.runAllTimers();
        expect(cb).toBeCalled();
    });

});
```
All tests should be passing and you should still have 100% coverage.