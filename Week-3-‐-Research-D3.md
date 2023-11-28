## Research D3 assignment 🤯
This week we got an introduction of D3. D3 is a JavaScript library for manipulating documents based on data. It makes it easier to change SVG elements, and then apply data-driven transformations to the document. D3 is mainly used for creating interactive and dynamic data visualizations on the web. It provides a powerful set of tools for working with data and generating visual representations, making it popular among developers for building custom and expressive data visualizations.

After the lesson about D3 I was still a bit lost about what D3 was specifically so I searched an read some more about it online. Here are some sources I used:
* [D3 website](https://d3js.org/)
* [Charts made with D3](https://d3-graph-gallery.com/)
* [Some more basic info about D3](https://www.itechoza.com/web-development/d3)
* [For explanation and helping with making a simple barchart](https://chat.openai.com/)

After reading and looking at these websites it became a lot clearer. Especially with the [Charts made with D3 website](https://d3-graph-gallery.com/) was really helpful because I instantly saw how and what you can make with D3. Really cool!

A simple bar chart made with D3 and svelte:

```Svelte
<script>
  import { onMount } from 'svelte';
  import * as d3 from 'd3';

  let data = [10, 20, 15, 25, 18];

  const svgWidth = 400;
  const svgHeight = 200;
  const barPadding = 5;

  onMount(() => {
    const svg = d3.select('#chart')
      .append('svg')
      .attr('width', svgWidth)
      .attr('height', svgHeight);

    svg.selectAll('rect')
      .data(data)
      .enter()
      .append('rect')
      .attr('x', (d, i) => i * (svgWidth / data.length))
      .attr('y', d => svgHeight - d)
      .attr('width', svgWidth / data.length - barPadding)
      .attr('height', d => d)
      .attr('fill', 'blue');
  });
</script>

<style>
  svg {
    border: 1px solid #ddd;
  }
</style>

<div id="chart"></div>
```
