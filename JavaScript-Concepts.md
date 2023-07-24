## Ternary Operator
condition ? return true expression : return false expression
## Destructuring

unpack values from arrays or properties from objects and assign them to a variable
### Array Destructuring

```
let newArray = ["Musab", "I", "Handsome"];    
let [noun, pronoun, adjective] = newArray; 

// The above can also be rewritten as this:  

let [noun, pronoun, adjective] = ["Musab", "I", "Handsome"];    

console.log(noun);    
console.log(pronoun);
```
```
let newArray = [a, b, c, d, e];

let [firstLetter, , , ,lastLetter] = [a, b, c, d, e];
```
### Object Destructuring
```
let personObject = {        
    name: "David",        
    age: 18,        
    height: "6ft 5in",        
    gender: "male",    
}    

let {name, age, height, gender} = personObject   
console.log(name, age, height, gender);

// You can also assign each of the destructured keys to new variables
let {name: personName, age: personAge, height: personHeight, gender: personGender} = personObject;
console.log(personName, personAge, personHeight, personGender);
```

## Template Literals
You can use the dollar sign and curly braces to embed **expressions** in template literals
```
function myName(Musab, Habeeb) {        
    alert("Musab Habeeb");    
}    

let display = `This displays my name ${myName()}`
```

## Objects in JavaScript

