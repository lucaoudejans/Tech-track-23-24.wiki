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