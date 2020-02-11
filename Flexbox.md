_The Flexible Box Module, usually referred to as flexbox, was designed as a one-dimensional layout model, and as a method that could offer space distribution between items in an interface and powerful alignment capabilities._

#### So many good sources:

[scrimba write code on the screen cast](https://scrimba.com/g/gflexbox) | [flexfroggy](https://flexboxfroggy.com/)
| [felxbox zombies - medium](https://medium.com/@waylonwalker/flexbox-zombies-90a004bdb078) | [Web Dev Simplified](https://www.youtube.com/watch?v=fYq5PXgSsbE) | [cheatsheet](https://www.freecodecamp.org/news/flexbox-the-ultimate-css-flex-cheatsheet/) | [simple cheatsheet](http://flexbox.malven.co/)|[yoksel cheatsheet](https://yoksel.github.io/flex-cheatsheet/) | [A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) | [A friendly tutorial for modern CSS layouts](https://internetingishard.com/html-and-css/flexbox/) | [explained tutorialspoin](https://www.tutorialspoint.com/flexbox) | [explained mdn](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox) | [The Complete CSS Flex Box Tutorial](https://medium.com/@js_tut/the-complete-css-flex-box-tutorial-d17971950bdc)


***


simple flexbox example:
```html
<html>
    <head>
        <link rel="stylesheet" href="basic.css">
        <link rel="stylesheet" href="index.css">
    </head>
    <body>
        <nav class="container">
            <div>Home</div>
            <div>Search</div>
            <div>Logout</div>
        </nav>
    </body>
</html>
```
index.css
```css
.container {
  border: 5px solid #ffcc5c;
}
```

basic.css
```css
.container > div {
  padding: 10px;
  text-align: center;
  font-size: 2em;
  color: #ffeead;
}

html, body {
  background-color: #ffeead;
  margin: 10px;
}

.container > div:nth-child(1) {
  background-color: #96ceb4;	
}

.container > div:nth-child(2) {
  background-color: #ff6f69;
}

.container > div:nth-child(3) {
  background-color: #88d8b0;
}
```


![](https://i.imgur.com/aYig3gr.png)

css:

```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
  flex-direction: row; <1-- DEFAULT-->
  justify-content: flex-start; /* DEFAULT */
}
```

![](https://i.imgur.com/gdIhpvj.png)

```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
  flex-direction: column;
justify-content: flex-start;
}
```
![](https://i.imgur.com/aYig3gr.png)


```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
  justify-content: space-around;
}
/* flex-start flex-end center space-around
space-between space-evenly */
```
![](https://i.imgur.com/kcRIRFi.png)
```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
}

.logout {
  margin-left: auto;
}
```

![](https://i.imgur.com/mt6HXqU.png)

shorthand
```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
}

.container > div {
  flex: 1;  /* responsive*/
  
  /*flex-grow, flex-shrink, flex-basis */
}
```
flex property

```html
<html>
    <head>
        <link rel="stylesheet" href="basic.css">
        <link rel="stylesheet" href="index.css">
    </head>
    <body>
        <div class="container">
            <div class="home">Home</div>
            <div class="search">Search</div>
            <div class="logout">Logout</div>
            <div>Profile</div>
        </div>
    </body>
</html>
```
```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
}

.container > div {
  flex: 1;
  
  /*flex-grow, flex-shrink, flex-basis */
}


.container > .search {
  flex: 2;
}
```
![](https://i.imgur.com/KgZl9VB.png)

```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
  height: 100%;
  align-items: stretch; /*default */
}
```

```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
  height: 100%;
  align-items: center;
}
```

![](https://i.imgur.com/WSgopEz.png)

```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
  height: 100%;
  align-items: center;
  justify-content: center;
}
```

![](https://i.imgur.com/NWMhVFo.png)

```css

```

```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
  height: 100%;
  align-items: center;
}

.logout {
  align-self: flex-start;
}

.home {
  align-self: flex-end;
}
```

![](https://i.imgur.com/7WI7vlM.png)


```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  height: 100%;
}

```

![](https://i.imgur.com/q5QeiMG.png)

```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
  flex-direction: column;
  justify-content: center;
  height: 100%;
  align-items: flex-end;
}
```
![](https://i.imgur.com/qiOkFUM.png)


```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
  flex-direction: column;
  justify-content: center;
  height: 100%;
  align-items: center;
}
```

![](https://i.imgur.com/MWVxy8Z.png)
wrap

```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
  flex-wrap: wrap;
/* flex-wrap: nowrap;*/
}

.container > div {
  width: 300px;
}
```

![](https://i.imgur.com/aNN88np.png)

```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
}

.home {
  flex: 1 1 0; /*shorthand*/

  /*
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: 0;
  */
}

.logout {
  flex: 1;
}
```
![](https://i.imgur.com/zfbYZgw.png)

```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
}

.item2 {
  order: 1;
}
```
![](https://i.imgur.com/Tyl78VV.png)


```css
.container {
  border: 5px solid #ffcc5c;
  display: flex;
}

.item1 {
  order: 1;
}

.item2 {
  order: 0;
}

.item3 {
  order: -1;
}
```
![](https://i.imgur.com/WoCPfo7.png)

navbar and breakpoints

```html
<html>
    <head>
        <link rel="stylesheet" href="basic.css">
        <link rel="stylesheet" href="index.css">
    </head>
    <body>
        <nav>
            <ul class="container">
                <li>Home</li>
                <li>Profile</li>
                <li class="search">
                    <input type="text" class="search-input" placeholder="Search">
                </li>
                <li>Logout</li>
            </ul>
        </nav>
    </body>
</html>
```

```css

.container {
  border: 5px solid #ffcc5c;
  display: flex;
}

.search {
  flex: 1;
}

@media all and (max-width: 600px) {
  .container {
    flex-wrap: wrap;
  }
  .container > li {
    flex: 1 1 50%;
  }
  
  .search > input {
    text-align: center;
  }
}

@media all and (max-width: 400px) {
  .container > li {
    flex: 1 1 100%;
  }
  .search {
    order: 1;
  }
}
```

![](https://i.imgur.com/J8JrSNY.png)
***














