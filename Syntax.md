# Keywords
+ Module Linking
  + `import`
  + `from`
  + `export`
+ Primitive Types
  + `Boolean`
  + `Number`
  + `String`
  + `Function`
  + `Void`
+ Decelerators
  + `let`
+ General
  + `return`
# Declaring variables
## Grammar
```
let identifier: type = value;
```
### booleans
```ts
let _true: Boolean = true;
let _false: Boolean = false;
```
### numbers
```ts
let _number: Number = 1;
```
### strings
```ts
let _string: String = 'define string';
```
### Functions
```ts
let _function: Function = (x: Number, y: Number): Number => {
  return(x);
};
```
# comments
```ts
// this is a comment
```
# Module Linking
## Import
```ts
import add from 'add.br';
```
## Export
```ts
export add;
```