// 'use strict'
// ////let be able to reassgin, or mutate a variable
// let year = 2023
// year=2024
// ////const wont allow mutation
// const newYear = 2023
// newYear = 2024
// ////var a global variable, also mutable, works like let
// var job = 'teacher'
// job = 'developer'
// ////declaring variable is not mandatory
// language= 'English'
// language= 'french'
// ////number
// const birthYear= 1994
// console.log(typeof birthYear);
// ////string
// const dayOfTheWeek = 'monday'
// console.log(dayOfTheWeek);
// ////boolean
// let todayIsMonday = true;
// console.log(todayIsMonday);
// console.log(typeof true);
// ////undefined
// let yourName;
// console.log(yourName);
// yourName = 'mark'
// console.log(yourName);
// console.log(typeof yourName);
// /////null 
// console.log(typeof null);
// ////symbol ES 6
// //// Creating a symbol
// const mySymbol = Symbol("uniqueSymbol");

// //// Using the symbol as a property key
// const obj = {
//   [mySymbol]: "This is a symbol property"
// };

// //// Accessing the property using the symbol
// console.log(obj[mySymbol]);

// ////bigInt
// const bigIntNumber = BigInt("1234567890123456789012345678901234567890");
// console.log(bigIntNumber);

// //// dynamic typing
// let todayIs = 'monday'
// todayIs = 12032023
// //// objects
// //object literals
// const worker01 = {
//   name: "david", age:27, occupation:'developer',
// }

// ////new keyword
// function Person(firstName, lastName, age) {
//   this.firstName = firstName;
//   this.lastName = lastName;
//   this.age = age;
// }

// let person = new Person("john", "doe", 30);

// console.log("Person:", person.firstName, person.lastName, person.age);

// ////destructuring

// const {name, age, occupation} = worker01
// console.log(name, age, occupation);
// ////functions
// ////decleratations
// function add (){
// return 2+3
// }
// const sub = function(){return 3-1}
// console.log(add());
// console.log(sub());

// ////infinity and -infinity
// console.log(Infinity < 2); 

// ////NAN example
// let newNumber = 7
// console.log(newNumber-'word')
// ////template literals
// let studentName = 'sarah'
// console.log('hello sarah');
// console.log('hello ' + studentName);
// console.log(`hello ${studentName}`);
// ////==== == !==
// let number = 2

// console.log(number=="2");
// console.log(number==="2");
// console.log(number!=="2");
// console.log(number!==2);