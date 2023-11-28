## Tuesday assignment 📆

### First assignment
The first assignment was to get different kinds of data as numbers with the map function. 
I found it quite easy but it was nice to refresh a bit, here is my solution:

```Javascript
const data = [
	1,
	2,
	"3",
	"4",
	5
]

function convertArrayStringsToNumbers() {
	let newData = data.map(item => {
		 return parseInt(item, 10);
	})

	console.log(newNumbers);
}

convertArrayStringsToNumbers();
```

### Second assignment
For the second assignment we had to make an array from data with names. We had to make sure only the first letter would become uppercase. I had done this before for another assignment but this was a while ago. It was a good excercise for me because I didn't know it immediately. 
Here is my solution:

```Javascript
const data = [
	"robert",
	"vincent",
	"lAuRa",
	"Cas",
	"wIMER",
	"rOOs"
];

function convertArrayStringsToCapitalized() {
	return name.charAt(0).toUpperCase() + name.slice(1).toLowerCase();

	console.log(newArray);
}

convertArrayStringsToCapitalized();
```

### Third assignment
For the last assignment it was a bit difficult at first, but I managed to make the exercise with some help. We needed to change the data.
This is my solution:

```Javascript
const data = [
	{
		name: "robert",
		age: "29",
		residence: "amsterdam",
		work: {
			title: "Lecturer",
			employer: "Hogeschool van Amsterdam"
		}
	},
	{
		name: "berend",
		age: "32",
		residence: "rotterdam",
		work: {
			title: "Front-end Developer",
			employer: "DEPT"
		}
	},
	{
		name: "ubaida",
		age: "26",
		residence: "Amersfoort",
		work: {
			title: "Project Manager",
			employer: "Clarify"
		}
	}
];

function transformArrOfObj(data) {
  return data

    .map(obj => ({
      name: obj.name.charAt(0).toUpperCase() + obj.name.slice(1).toLowerCase(),
      age: Number(obj.age),
      residence: obj.residence
    }));
}

const transformedData = transformArrOfObj(data);

console.log(transformedData);
```