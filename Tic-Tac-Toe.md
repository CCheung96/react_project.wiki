**export** JavaScript keyword makes this function accessible outside of this file. 
**default** JavaScript keyword tells other files using your code that it’s the main function in your file.

App.js
```
export default function Square() {
  return <button className="square">X</button>;
}
```
<button> is a JSX element. A JSX element is a combination of JavaScript code and HTML tags that describes what you’d like to display. className="square" is a button property or prop that tells CSS how to style the button.

## Spread Syntax vs Rest Syntax
**Spread syntax** "expands" an array into its elements, while **rest syntax** collects multiple elements and "condenses" them into a single element. 
```
function sum(x, y, z) {
  return x + y + z;
}
const numbers = [1, 2, 3];

console.log(sum(...numbers));
// Spread syntax. Expected output: 6

console.log(sum.apply(null, numbers));
// Rest syntax? Expected output: 6
```