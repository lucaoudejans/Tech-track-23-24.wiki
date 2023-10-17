**Tuesday - first assignment**

```javascript 
/*  The following array contains multiple data types.
	Normalize them by converting them all to numbers using a function
	and log the result in the console */

const data = [
	1,
	2,
	"3",
	"4",
	5
]

function convertArrayStringsToNumbers() {
	/* Your code here should convert the data array to an array containing only numbers and no strings and log the code to the console. */
}

/* Solution: */
const data = [
	1,
	2,
	"3",
	"4",
	5
]

function convertArrayStringsToNumbers() {
	let numberArray = data.map(Number)

	console.log(numberArray)
}
