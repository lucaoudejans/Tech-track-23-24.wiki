## Working async - guestspeaker Danny 🌊
In this guestlesson we learned to work async with javascript. Normally Javascript code is read from top to bottom. However, when you use async  programming it provides flexibility to determine when specific code segments are executed. It is helpful for several reasons, particularly when dealing with tasks that might take some time to complete, such as fetching data from a server, reading from a file, or handling user input. Danny spoke about a few options to use async:

### Callbacks
Danny explained that a callback is a function that is passed as an argument to another function. It is intended to be executed after the completion of a specific task or at a certain point in the future. So it's running in the background and when this is done, it will 'callback' the function. An example from the lesson:
<img width="685" alt="Scherm­afbeelding 2023-11-28 om 21 07 48" src="https://github.com/lucaoudejans/Tech-track-23-24/assets/96444157/2ba0fa21-713a-4356-8b3d-66bc180491bd">

### Promises
A Promise represents the eventual completion or failure of an async operation and it's resulting value. Promises provide a cleaner and more structured way to handle async code compared to callbacks. Here's a example from the lesson:

<img width="685" alt="Scherm­afbeelding 2023-11-28 om 21 11 21" src="https://github.com/lucaoudejans/Tech-track-23-24/assets/96444157/63f1e9cb-679b-4679-af9f-b191a67bc54c">

### Async / await
Async / await is the next step from promises. The async keyword is used to define a function that returns a promise, and the await keyword is used inside an async function to wait for a promise to be fulfilled. An example from the lesson:

<img width="685" alt="Scherm­afbeelding 2023-11-28 om 21 13 59" src="https://github.com/lucaoudejans/Tech-track-23-24/assets/96444157/1982bb06-2fe4-4a2e-849a-47a5af11fac2">



