### Install `babel-preset-env`:
```bash
npm i -D babel-preset-env
```
And add a `.babelrc` file to your root:
```json
{
    "presets": ["env"]
}
```

### Add a file to test:
Create a `src` folder and add a `Person.js` file to it:

```javascript
class Person {
    set name(value) {
        this._firstName = value.first;
        this._lastName = value.last;
    }

    get name() {
        return {
            first: this._firstName,
            last: this._lastName
        };
    }

    sayHello() {
        let result = 'Hello';
        if (this._firstName && this._lastName) {
            result = `${result}, my name is ${this._firstName} ${this._lastName}`;
        }
        return result;
    }
}

export default Person;
```

### Add a test file:
Delete the `MyFirstTest.test.js` file you created in the previous step and add a `Person.test.js` file to the `tests` folder:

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
});
```