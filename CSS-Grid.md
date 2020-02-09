_CSS Grid Layout is the most powerful layout system available in CSS. It is a 2-dimensional system, meaning it can handle both columns and rows, unlike flexbox which is largely a 1-dimensional system. You work with Grid Layout by applying CSS rules both to a parent element (which becomes the Grid Container) and to that element's children (which become Grid Items)._


<a href="#1">HTML code without CSS Grid</a> 

 <a href="#3">with CSS Grid for 3 columns and 2 rows</a> | <a href="#4">with CSS Grid for 2 columns and 3 rows</a>  

<a href="#5">CSS Grid with auto responsive</a> | <a href="#6">CSS grid with fractions</a> | <a href="#7">using repeat</a>| <a href="#8">positioning</a>

<a href="#9">responsive height</a> | <a href="#10">template area</a> | <a href="#11">implicit rows</a> | <a href="#12">photo gallery</a> | <a href="#13">named lines</a> | <a href="#14">justify-content and align-content</a>
***

**Sources:**

write code and watch a tutorial on [scrimba](https://scrimba.com/g/gR8PTE)

[css-tricks almanac](https://css-tricks.com/almanac)


***


<h3 id="1">
HTML code without CSS Grid:
</h3>

```html
<html>
    <head>
        <link rel="stylesheet" href="basic.css">
        <style>
        </style>
    </head>
    <body>
        <div class="container">
            <div>1</div>
            <div>2</div>
            <div>3</div>
            <div>4</div>
            <div>5</div>
            <div>6</div>
        </div>
    </body>
</html>
```

<h3 id="2">
(basic.css)
</h3>

```css
.container > div {
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 2em;
    color: #ffeead;
}

html, body {
  background-color: #ffeead;
  margin: 10px;
}

.container > div:nth-child(1n) {
  background-color: #96ceb4;	
}

.container > div:nth-child(3n) {
  background-color: #88d8b0;
}

.container > div:nth-child(2n) {
      background-color: #ff6f69;
}

.container > div:nth-child(4n) {
      background-color: #ffcc5c;
}
```


![](https://i.imgur.com/cztYbWT.png)


***


<h3 id="3">
with CSS Grid for 3 columns and 2 rows:
</h3>

```HTML
<html>
    <head>
        <link rel="stylesheet" href="basic.css">
        <style>
            .container {
                display: grid;
                grid-template-columns: 100px auto 100px; <--! 3 columns, auto for responsivness -->
                grid-template-rows: 50px 50px; <--! 2 rows -->
                grid-gap: 3px;
            }
        </style>
    </head>
    <body>
        <div class="container">
            <div>1</div>
            <div>2</div>
            <div>3</div>
            <div>4</div>
            <div>5</div>
            <div>6</div>
        </div>
    </body>
</html>
```

![](https://i.imgur.com/W3LzxpL.png)

***

<h3 id="4"> 
with CSS Grid for 2 columns and 3 rows:
</h3>

```HTML
<html>
    <head>
        <link rel="stylesheet" href="basic.css">
        <style>
            .container {
                display: grid;
                grid-template-columns: 100px auto;  <--! 2 columns, auto for responsivness -->
                grid-template-rows: 50px 50px 200px; <--! 2 rows -->
                grid-gap: 3px;
            }
        </style>
    </head>
    <body>
        <div class="container">
            <div>1</div>
            <div>2</div>
            <div>3</div>
            <div>4</div>
            <div>5</div>
            <div>6</div>
        </div>
    </body>
</html>
```
![](https://i.imgur.com/qCpOioA.png)



***

<h3 id="5"> 
index.css with auto responsive:
</h3>

```css
.container {
    display: grid;
    grid-template-columns: 100px auto 100px; <--! auto is responsive -->
    grid-template-rows: 50px 50px;
    grid-gap: 3px;
}
```

![](https://i.imgur.com/ZIrx13y.png)

<h3 id="6">
 CSS grid with fractions
</h3>

```css
.container {
   display: grid;
   grid-template-columns: 1fr 1fr 1fr; <--! 3 columns, fr-fractions units for responsivness -->
   grid-template-rows: 50px 50px;
   grid-gap: 3px;
}
```

![you get:](https://i.imgur.com/ZGNhB2y.png)

```css
.container {
    display: grid;
    grid-template-columns: 1fr 2fr 1fr; <--! second columns is twice as big as 1 fraction -->
    grid-template-rows: 50px 50px;
    grid-gap: 3px;
}
```

![](https://i.imgur.com/GM3gKJg.png)


-----

<h3 id="7">
using repeat:
</h3>


```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr); <--! first parameter is the no. of columns, second the value -->
    grid-template-rows: repeat(2, 50px);
    grid-gap: 3px;
}
```

* shorthand method:

```css
.container {
    display: grid;
    grid-template: repeat(2, 50px) / repeat(3, 1fr);   <--! shorthand method; starts with rows, ends with columns -->`
    grid-gap: 3px;
}
```

------
<h3 id="8"> 
Positioning
</h3>

```css
.container {
    display: grid;
    grid-gap: 3px;
    grid-template-columns: repeat(2, 1fr);
    grid-template-rows: 40px 200px 40px;
}

.header {
    grid-column-start: 1;
    grid-column-end: 3;   <--! 2 columns and 3 column lines, one separates the first and last -->
}

.menu {}

.content {}

.footer {}
```

![you get](https://i.imgur.com/QA6gPq4.png)

or

```css
.header {
    grid-column: 1 / 3;
}

```
(index.html)
```html
<html>
    <head>
        <link rel="stylesheet" href="index.css">
        <link rel="stylesheet" href="basic.css">
    </head>
    <body>
        <div class="container">
            <div class="header">HEADER</div>
            <div class="menu">MENU</div>
            <div class="content">CONTENT</div>
            <div class="footer">FOOTER</div>
        </div>
    </body>
</html>
```


```css
.container {
    display: grid;
    grid-gap: 3px;
    grid-template-columns: repeat(2, 1fr);
    grid-template-rows: 40px 200px 40px;
}

.header {
    grid-column: 1 / 3;
}

.menu {}

.content {}

.footer {
    grid-column: 1 / span 2;
}
```
![you get](https://i.imgur.com/rhm0dXa.png)


or 

```css
.footer {
    grid-column: 1 / 3;
}
```

the better solution: 

```css
.footer {
    grid-column: 1 / -1; <--! start at first column line and targets the last column line -->
}
```


```css
.container {
    display: grid;
    grid-gap: 3px;
    grid-template-columns: 1fr 4fr;
    grid-template-rows: 40px 200px 40px;
}

.header {
    grid-column: 1 / -1;
}

.menu {}

.content {}

.footer {
    grid-column: 1 / -1;
}
```

![the result](https://i.imgur.com/qc7NqRz.png)

the best solution:

```css
.container {
    display: grid;
    grid-gap: 3px;
    grid-template-columns: repeat(12, 1fr);  <--! for more flexibility -->
    grid-template-rows: 40px 200px 40px;
}

.header {
    grid-column: 1 / -1;
}

.menu {}

.content {
    grid-column: 2 / -1;  <--! repair the layout -->
}

.footer {
    grid-column: 1 / -1;
}
```


full layout:

```css
.container {
    display: grid;
    grid-gap: 3px;
    grid-template-columns: repeat(12, 1fr);
    grid-template-rows: 40px 200px 40px;
}

.header {
    grid-column: 2 / -1; <--! changed -->
}

.menu {
    grid-row: 1 / 3; <--! starts from the first to the third-row lines of four row lines -->
}

.content {
    grid-column: 2 / -1;
}

.footer {
    grid-column: 1 / -1;
}
```
![](https://i.imgur.com/j0b4TIw.png)

-----

<h3 id="9"> 
responsive height:
</h3>

```css
.container {
    height: 100%;  <--! responsive -->
    display: grid;
    grid-gap: 3px;
    grid-template-columns: repeat(12, 1fr);
    grid-template-rows: 40px auto 40px;     <--! responsive -->
}

.header {
    grid-column: 1 / -1;
}

.menu {}

.content {
    grid-column: 2 / -1;
}

.footer {
    grid-column: 1 / -1;
}
```


***


<h3 id="10">
template area:
</h3>

```css
.container {
    height: 100%;
    display: grid;
    grid-gap: 3px;
    grid-template-columns: repeat(12, 1fr);
    grid-template-rows: 40px auto 40px;
    grid-template-areas: 
        "h h h h h h h h h h h h"
        "m c c c c c c c c c c c"
        "f f f f f f f f f f f f";
}

.header {
    grid-area: h;
}

.menu {
    grid-area: m;
}

.content {
    grid-area: c;
}

.footer {
    grid-area: f;
}
```

![](https://i.imgur.com/ZWpuvfT.png)


```css
.container {
    height: 100%;
    display: grid;
    grid-gap: 3px;
    grid-template-columns: repeat(12, 1fr);
    grid-template-rows: 40px auto 40px;
    grid-template-areas: 
        "m h h h h h h h h h h h" <--! changed -->
        "m c c c c c c c c c c c"
        "f f f f f f f f f f f f";
}

.header {
    grid-area: h;
}

.menu {
    grid-area: m;
}

.content {
    grid-area: c;
}

.footer {
    grid-area: f;
}
```

![](https://i.imgur.com/zsd1rmj.png)


or:
```css
.container {
    height: 100%;
    display: grid;
    grid-gap: 3px;
    grid-template-columns: repeat(12, 1fr);
    grid-template-rows: 40px auto 40px;
    grid-template-areas: 
        ". h h h h h h h h h h ."
        "m c c c c c c c c c c c"
        ". f f f f f f f f f f .";
}

.header {
    grid-area: h;
}

.menu {
    grid-area: m;
}

.content {
    grid-area: c;
}

.footer {
    grid-area: f;
}
```

![](https://i.imgur.com/z0AGRZe.png)

------
<h3 id="11">
implicit rows:
</h3>

```css
.container {
    display: grid;
    grid-gap: 5px;
    grid-template-columns: repeat(auto-fit, minmax(100px, 1fr)); <--! responsive -->
    grid-template-rows: repeat(2, 100px);
}
```

![](https://i.imgur.com/HK1Y1kU.png)

-----
<h3 id="12">
photo gallery
</h3>

```html
<html>
    <head>
        <link rel="stylesheet" href="index.css">
        <link rel="stylesheet" href="basic.css">
    </head>
    <body>
        <div class="container">
            <div><img src="img/normal1.jpg"/></div>
            <div class="vertical"><img src="img/vertical1.jpg"/></div>
            <div class="horizontal"><img src="img/horizontal1.jpg"/></div>
            <div><img src="img/normal2.jpg"/></div>
            <div><img src="img/normal3.jpg"/></div>
            <div class="big"><img src="img/big1.jpg"/></div>
            <div><img src="img/normal4.jpg"/></div>
            <div class="vertical"><img src="img/vertical2.jpg"/></div>
            <div><img src="img/normal5.jpg"/></div>
            <div class="horizontal"><img src="img/horizontal2.jpg"/></div>
            <div><img src="img/normal6.jpg"/></div>
            <div class="big"><img src="img/big2.jpg"/></div>
            <div><img src="img/normal7.jpg"/></div>
            <div class="horizontal"><img src="img/horizontal3.jpg"/></div>
            <div><img src="img/normal8.jpg"/></div>
            <div class="big"><img src="img/big3.jpg"/></div>
            <div><img src="img/normal9.jpg"/></div>
            <div class="vertical"><img src="img/vertical3.jpg"/></div>
        </div>
    </body>
</html>
```
```css
.container {
    display: grid;
    grid-gap: 5px;
    grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
    grid-auto-rows: 75px;
    grid-auto-flow: dense;
}

.horizontal {
    grid-column: span 2;
}

.vertical {
    grid-row: span 2;
}

.big {
    grid-column: span 2;
    grid-row: span 2;
}
```

![](https://i.imgur.com/9H0HK3S.png)

-----
<h3 id="13">
named lines
</h3>

```css
.container {
    height: 100%; 
    display: grid;
    grid-gap: 3px;
    grid-template-columns: [main-start] 1fr [content-start] 5fr [content-end main-end];
    grid-template-rows: [main-start] 40px [content-start] auto [content-end] 40px [main-end]; 
}

.header {
    grid-column: main;
}

.menu {}

.content {
    grid-area: content;
}

.footer {
    grid-column: main;
}

```

![](https://i.imgur.com/epiOUBi.png)
<h3 id="14">
633	
justify-content and align-content
634	
</h3>


```css
.container {
    border: 1px solid black;
    height: 100%;
    display: grid;
    grid-gap: 5px;
    grid-template-columns: repeat(3, 100px);
    grid-template-rows: repeat(2, 100px);
    justify-content: end;               <--! also star, center-->
}
```
![](https://i.imgur.com/cAJHDJp.png)
```css
.container {
    border: 1px solid black;
    height: 100%;
    display: grid;
    grid-gap: 5px;
    grid-template-columns: repeat(3, 100px);
    grid-template-rows: repeat(2, 100px);
    justify-content: center;  <--! also space-between, space-evenly, space-around-->space-between
    align-content: end;
}
```
![](https://i.imgur.com/GL0ihvE.png)
***

auto-fit vs auto- fill

```css
.container {
    border: 1px solid black;
    display: grid;
    grid-gap: 5px;
    grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
    grid-template-rows: 100px 100px;
}

.container2 {
    border: 1px solid black;
    display: grid;
    grid-gap: 5px;
    grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
    grid-template-rows: 100px 100px;
}
```

![](https://i.imgur.com/SSP4nOZ.png)


https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-columns

https://css-tricks.com/almanac/properties/g/grid-rows-columns/

https://css-tricks.com/snippets/css/complete-guide-grid/



made with :heart: