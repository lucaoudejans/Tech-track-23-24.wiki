## Putting my data in D3 🕹️
After the last lesson, it was time to try it for ourselves. I have used the sources from last lesson in order to make a simple barchart. At first it was really difficult for me because it was still new. So I refreshed my mind and got to work. After looking online I was really looking forward to use D3 more because I saw such cool visualizations online.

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
