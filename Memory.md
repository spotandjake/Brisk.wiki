# Memory
***
## Process
+ Store
  + Malloc
+ Read
## Type Id
***
+ Function: 1
+ Closure: 2
+ Boolean: 3
+ String: 4
+ Number: 5
+ Array: 6
+ Parameters: 7
## Layout
***

```ts
interface Memory {
  pointer: i32;
  memory: CommonHeader[];
}
```
## Data Header
***

```ts
interface CommonHeader {
  rtId:   i32;
  rtSize: i32;
  // Payload starts here
}
```
# Types
***

```ts
interface Function {
  CommonHeader: CommonHeader[];
  index: i32[];
  closure: i32[];
}
```
```ts
interface Closure {
  CommonHeader: CommonHeader[];
  mem_ptr: [length];
}
```
```ts
interface Boolean {
  CommonHeader: CommonHeader[];
  value: [];
}
```
```ts
interface String {
  CommonHeader: CommonHeader[];
  char: i32[length];
}
```
```ts
interface Array {
  CommonHeader: CommonHeader[];
  mem_ptr: [length];
}
```
```ts
interface Parameter {
  CommonHeader: CommonHeader[];
  mem_ptr: [length];
}
```