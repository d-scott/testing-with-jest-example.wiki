### Update test file:
Add some more tests to `Person.test.js`:

```javascript
import Person from '../src/Person';

describe('Person', () => {
    let instance = new Person();

    describe('before setting name', () => {

        it('should return a name object with undefined properties', () => {
            expect(instance.name).toEqual({
                first: undefined,
                last: undefined
            });
        });

        it('should say hello without an introduction', () => {
            expect(instance.sayHello()).toEqual('Hello');
        });

    });

    describe('after setting name', () => {

        beforeAll(() => {
            instance.name = {
                first: 'Joe',
                last: 'Bloggs'
            };
        });

        it('should return a name object with defined properties', () => {
            expect(instance.name).toEqual({
                first: 'Joe',
                last: 'Bloggs'
            });
        });

        it('should say hello with an introduction', () => {
            expect(instance.sayHello()).toEqual('Hello, my name is Joe Bloggs');
        });

    });

});
```