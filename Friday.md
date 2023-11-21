# SVG 🙁
Todays lesson was dedicated to SVG (Scalable Vector Graphs). It was a helpful lesson, because I will definitely need it in the future. 
After the explanation we started working on it ourselves. I got a random emoji and tried to make it a duplicate (or something that comes near to the original). Overall, it was a good lesson.
Codepen link: https://codepen.io/lucaoudejans/pen/LYqPOME
The code I used:

```HTML
<svg>
  <defs>
    <linearGradient id="Gradient2" x1="0" x2="0" y1="0" y2="1">
      <stop offset="0%" stop-color="#F2E422" />
      <stop offset="50%" stop-color="#F4AE14" />
      <stop offset="100%" stop-color="#F77605" />
    </linearGradient>
    <linearGradient id="Gradient1" x1="0" x2="0" y1="0" y2="1">
      <stop offset="0%" stop-color="#FDF8E1" />
      <stop offset="25%" stop-color="#F3CF59" />
      <stop offset="50%" stop-color="#FFBF40" />
      <stop offset="75%" stop-color="#F7B037" />
      <stop offset="100%" stop-color="#F77605" />
    </linearGradient>
  </defs>
    
  
  <circle cx="100" cy="75" r="65" fill="url(#Gradient1)" stroke="url(#Gradient2)" stroke-width="5"/>
  
  <ellipse cx="80" cy="60" rx="8" ry="15" fill="#8C4F1A"/>     
  <ellipse cx="120" cy="60" rx="8" ry="15" fill="#8C4F1A"/>
  
  <path d="m 70 110 c 20 -20 40 -20 60 0" stroke="#8C4F1A" stroke-width="5" fill="none"/>

</svg>

<button>Darkmode</button>
```

used links:
* https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Gradients
* https://coolors.co/gradient-maker/fdf8e1-f3cf59-ffbf40-f7b037-8c4f1a?position=0,24,50,74,100&opacity=100,100,100,100,100&type=linear&rotation=180
* https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Basic_Shapes