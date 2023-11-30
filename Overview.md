## My final website 🧙🏼‍♂️

I start my website with a list of characters.

<img width="700" alt="Scherm­afbeelding 2023-11-30 om 11 30 04" src="https://github.com/lucaoudejans/Tech-track-23-24/assets/96444157/2c62c7c9-3e46-4c70-be87-98122b4cf303">

Because I had found a dataset with many people, I filtered seven characters from there. Firstly, I fetched the dataset (api) en then I filtered the certain characters that I want to focus on. This is the code that I have used.
```Javascript
  onMount(async () => {

    try {
		const desiredCharacters = ['Harry Potter', 'Hermione Granger', 'Ron Weasley', 'Draco Malfoy', 'Neville Longbottom', 'Severus Snape', 'Sirius Black'];

	const response = await fetch('https://hp-api.onrender.com/api/characters');
	const data = await response.json();

	const filteredCharacters = data.filter(character => desiredCharacters.includes(character.name));

// adding value to the characters (data)
	selectedCharacterHarryData = filteredCharacters.find(character => character.name === 'Harry Potter');
	selectedCharacterHermioneData = filteredCharacters.find(character => character.name === 'Hermione Granger');
	selectedCharacterRonData = filteredCharacters.find(character => character.name === 'Ron Weasley');
	selectedCharacterNevilleData = filteredCharacters.find(character => character.name === 'Neville Longbottom');
	selectedCharacterDracoData = filteredCharacters.find(character => character.name === 'Draco Malfoy');
	selectedCharacterSiriusData = filteredCharacters.find(character => character.name === 'Sirius Black');
	selectedCharacterSnapeData = filteredCharacters.find(character => character.name === 'Severus Snape');

	console.log('Gefilterde karakters:', filteredCharacters);

	} catch (error) {
	console.error('Er was een probleem met de fetch-operatie:', error);
	}
```
I added a console log to check if there would come an array with the seven characters. This worked!
The next thing I added, is when you click on one of the characters the user will automatically scroll to the characters section. Here's the code that I have used for it:
```HTML
	<section class="charactersection">
		<h1>Choose your character</h1>

			<ul>
				<li><img class="harry" src="images/harry.png" alt="harry"></li>
				<li><img class="hermelien" src="images/hermelien.png" alt="hermelien"></li>
				<li><img class="ron" src="images/ron.png" alt="ron"></li>
				<li><img class="neville" src="images/neville.png" alt="neville"></li>
				<li><img class="draco" src="images/draco.png" alt="draco"></li>
				<li><img class="sirius" src="images/sirius.png" alt="sirius"></li>
				<li><img class="snape" src="images/sneep.png" alt="snape"></li>
			</ul>

			<div class="harryClick"></div>

			<button>watch the stats!</button>
	</section>

	<section class="harrysection">
		<h1>harry</h1>
		<img src="../images/harrypotterstaand.png" alt="">
```
```Javascript

    function scrollToSection(targetClass) {
      const targetSection = document.querySelector(`.${targetClass}`);

      if (targetSection) {
        targetSection.scrollIntoView({ behavior: 'smooth' });
      }
    }

    document.querySelectorAll('.harry').forEach((harryElement) => {
      harryElement.addEventListener('click', () => {
        scrollToSection('harrysection');
      });
    });
```

In this example I only chose the image for Harry Potter.
When this worked I wanted to show certain data from the database. I used the {if} tag for this. Here is the code I used:
```HTML
		{#if selectedCharacterHarryData}
      <ul class="datalist">
        <li>Name: {selectedCharacterHarryData.name}</li>
		<li>Hair color: {selectedCharacterHarryData.hairColour}</li>
        <li>House: {selectedCharacterHarryData.house}</li>
		<li>Hogwarts student: {selectedCharacterHarryData.hogwartsStudent}</li>
        <li>Species: {selectedCharacterHarryData.species}</li>
        <li>Ancestry: {selectedCharacterHarryData.ancestry}</li>
        <li>alive: {selectedCharacterHarryData.alive}</li>
        <li>Patronus: {selectedCharacterHarryData.patronus}</li>
      </ul>
    	{/if}
	</section>
```
After these changes, my website looked like this

<img width="700" alt="Scherm­afbeelding 2023-11-30 om 11 40 33" src="https://github.com/lucaoudejans/Tech-track-23-24/assets/96444157/6089c4cc-f8ef-4c2d-93a6-63d71af9d255">

I wanted to add D3 components, so I made a component folder and started with a barchart.

<img width="700" alt="Scherm­afbeelding 2023-11-30 om 11 41 55" src="https://github.com/lucaoudejans/Tech-track-23-24/assets/96444157/d6482bf0-d34b-41b8-88cd-af2513092808">

I linked it in my +page.svelte code like this

```Javascript
import Barchart from '../components/Barchart.svelte';
```
```HTML
		<Barchart />
```

I decided to make the barchart more interactive because making a barchart is quite easy. This is the code I made to hover over the charts
```Javascript
    function handleMouseOver(event, d) {
        const studentNames = d.students || [];


        let tooltip = d3.select('.tooltip');

        if (tooltip.empty()) {

        tooltip = d3.select('body')
            .append('div')
            .attr('class', 'tooltip')
            .style('position', 'absolute')
            .style('color', 'black')
            .style('background-color', 'white')
            .style('border', '1px solid #ccc')
            .style('border-radius', '5px')
            .style('box-shadow', '0 2px 4px rgba(0, 0, 0, 0.1)')
            .style('display', 'block');
        }

    tooltip
      .html(`<strong>Students:</strong> ${getTooltipContent(d)}`)
      .style('left', event.pageX + 'px')
      .style('top', event.pageY + 'px');

    console.log('Student Names:', studentNames);
  }

  function handleMouseOut() {

    d3.select('.tooltip').remove();
  }

  function getTooltipContent(data) {
    if (data.category === 'deceased') {
      return 'Sirius Black<br>Severus Snape';
    } else {
      return data.students.join('<br>');
    }
  }
```

I had some issues with the tooltip. It wasn't showing up. So I added a function to remove the tooltip if there was one before the hovering. This worked. I also added a console.log to see if the names were correctly put in the tooltip.

I also made a dotplot. I wanted to make it more interactive but I didn't had much time more. I hope to do this in the future!

<img width="700" alt="Scherm­afbeelding 2023-11-30 om 11 43 43" src="https://github.com/lucaoudejans/Tech-track-23-24/assets/96444157/2bfad798-0978-4ea1-a29b-6bd735414544">

Here is the final look of my data section. I would love to make it more interactive and a bit better but unfortunately I didn't have enough time. I will definitely work on it more!

<img width="1412" alt="Scherm­afbeelding 2023-11-30 om 11 47 32" src="https://github.com/lucaoudejans/Tech-track-23-24/assets/96444157/8becac1f-9137-4063-8af1-25dd4ff644e6">
