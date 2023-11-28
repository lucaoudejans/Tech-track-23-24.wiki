## Temporal data 🕰️
I've never thought about it, but using temporal data can be very difficult. Laura told about using temporal data and why you need to stay alert when using it. Firstly, there are different calendars and timezones. Because of that, you need to think for yourself how and with what time you want to show this. 

Laura told an interesting fact, because javascript counts from 01-01-1970. When you are using time with Javascript you need to keep that fact in mind. She gave us an exercise to put in our terminal:

```Javascript
Date.now();

const today = new Date();

today.toString();

const tomorrow = new Date ('2023-11-28')

tomorrow.toString();

const aDate = new Date (2023, 11, 28);

aDate.toString();

tomorrow.getTime() - today.getTime();

console.log(tomorrow.getTime() - today.getTime())

console.log(today)
```