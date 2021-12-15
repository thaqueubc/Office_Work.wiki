## Get the last date of a month(dynamically):
   - Setting the day parameter to 0 means one day less than the first day of the month which is the last day of the previous month.
     ![date](https://github.com/thaqueubc/Office_Work/blob/main/images/7.jpg)
  
## Ajax call to invoke the Controller:
   - Use an Ajax call on **JS** file and it will invoke the **MVC** controller method to call the REST API.
      ![ajax](https://github.com/thaqueubc/Office_Work/blob/main/images/ajax.jpg)

## Add or Remove Options from a Dropdown using jquery:
   - A Good Resource: https://paulund.co.uk/add-and-remove-options-in-select-using-jquery

## JavaScript and LINQ:

Although JavaScript does not formally implement a LINQ component to the language at this time, they do implement some similar methods.   For those C# developers that enjoy using the LINQ component of C#, the following are examples of equivalent methods between the two.

These samples were copied and slightly modified from Dan B. The direct link to his page is: 
[DanB-JSLINQ](https://gist.github.com/DanDiplo/30528387da41332ff22b)

```
#!JavaScript

// A simple array of "person" objects
var people = [ 
	{ name: "John", age: 20 }, 
	{ name: "Mary", age: 35 }, 
	{ name: "Arthur", age: 78 }, 
	{ name: "Mike", age: 27 }, 
	{ name: "Judy", age: 42 }, 
	{ name: "Tim", age: 8 } 
];

// "filter" is equivalent to Where
var youngsters = people.filter(function (item) {
	return item.age < 30;
});
console.log("People younger than 30", youngsters);


// "map" is equivalent to Select
var names = people.map(function (item) {
	return item.name;
});
console.log("Just the names of people", names);


// "every" is equivalent to All
var allUnder40 = people.every(function (item) {
	return  item.age < 40;
});
console.log("Are all people under 40?", allUnder40); // false


// "some" is equivalent to Any
var anyUnder30 = people.some(function (item) {
	return  item.age < 30;
});
console.log("Are any people under 30?", anyUnder30); 


// "reduce" is "kinda" equivalent to Aggregate (and also can be used to Sum)
var aggregate = people.reduce(function (item1, item2) {
	return  { name: '', age: item1.age + item2.age };
});
console.log("Aggregate age", aggregate.age); // { age: 210 }


// "sort" is "kinda" like OrderBy (but it sorts the array in place - eek!)
var orderedByName = people.sort(function (a, b) {
	return  a.name > b.name ? 1 : -1;
})
console.log("Ordered by name", orderedByName); 


// you can chain function calls 
var namesOfPeopleOver30OrderedDesc = people.filter(function (person) {
	return person.age > 30;
}).map(function (person) {
	return person.name;
}).sort(function (a, b) {
	return a < b ? 1 : -1;
});

console.log("The names of all people over 30 ordered by name descending", namesOfPeopleOver30OrderedDesc);

```