## What is HTML5?

* HTML stands for HyperText Markup Language.

* HTML is the standard markup language for Web pages.

* HTML elements are the building blocks of HTML pages.

* [HTML elements are represented by <> tags.](https://www.w3schools.com/html/html_elements.asp)

***
The most interesting new HTML5 elements are: 

[New semantic elements](https://www.w3schools.com/html/html5_new_elements.asp) like \<header\>, \<footer\>, \<article\>, and \<section\>.

New multimedia elements: [\<audio\> and \<video\>](https://www.w3schools.com/tags/ref_av_dom.asp).

[New attributes of form elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input) like number, date, time, calendar, and range. 

New graphic elements: [\<svg\>](https://www.w3schools.com/graphics/svg_intro.asp) and [\<canvas\>](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API).


***

### HTML5 default template with Hello World
```html 

<!DOCTYPE html> <!--HTML5 declaration is not an HTML tag; it is an instruction to the web browser about what version of HTML the page is written in-->
<html>
    <head>  <!--element is a container for metadata (data about data) and is placed between the <html> tag and the <body> tag -->
        <title>Learning HTML</title> <!-- page title -->
        <meta charset="UTF-8"> <!-- Character Encoding -->
        <meta name="desctiption" content="My first HTML website"> <!-- summarizes your web page. Search engines typically show the Meta description in search results below your Title tag. --> 
        <meta name="viewport" content="width=device-width, intial-scale=1.0"> <!-- Responsive Web Design viewport -->
        <meta name="tutorial" content="HTML, CSS, XML, JavaScript"> <!-- Define keywords for search engines -->
        <link rel="stylesheet" href="index.css"> <!-- Link to an external style sheet --> 
        <meta name="author" content="John Doe"> <!-- Define the author of a page -->
        <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.0.6/css/all.css"> <!-- Link to an external style sheet -->
    </head>
    <body> <!-- The <body> element contains all the contents of an HTML document, such as text, hyperlinks, images, tables, lists, etc. -->
        <!-- random comment-->
        <h1 id="h1">Hello World!</h1>   
        <script src="index.js"></script> <!--Point to an external JavaScript file-->
    </body>
</html> 
```

### HTML 5 Elements
more about HTML 5 elements [here](https://www.w3schools.com/html/html5_new_elements.asp)

```html

<!DOCTYPE html>
<html>
    <head>
        <title>Learning HTML</title>
        <meta name="description" content="My first HTML page">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <link rel="stylesheet" type="text/css" href="index.css">        
    </head>
    
    <body>
        <header>
            <nav>
                Navigation bar
            </nav>
        </header>
        <section>
            <main>
                <article>
                    Article
                </article>
                <article>
                    Article
                </article>
                <article>
                    Article
                </article>
                <article>
                    Article
                </article>
            </main>
            <aside>
            </aside>
        </section>
        <footer>
            Footer
        </footer>
        <script src="index.js"></script>
    </body>
</html>
```

![](https://i.imgur.com/b7OHPnh.png)

### example of html5 layout made with [css file](https://github.com/cnedelcu/testing1234/blob/master/indexcss.md)

```html
<!DOCTYPE html>
<html lang="en-US">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <link rel="stylesheet" type="text/css" href="index.css">
    </head>
    <body id="home" class="open-left">
        <section class="center">
            <header>
                <nav>
                    Navigation
                </nav>
            </header>
            <section>
                <main>
                    <article>
                        <figure class="hero">
                            <img src="https://picsum.photos/1200/440/?image=201" alt="A laptop with a mouse on a desk and a pair of glasses."/>
                            <figcaption>
                                The figure image caption
                            </figcaption>
                        </figure>
                    </article> 
                </main>
            </section>          
            <footer>
            </footer>
        </section>
        <script type="text/javascript" src="index.js"></script>
    </body>
</html>
```

![](https://i.imgur.com/6xwQ8VW.png)

### embeded video

```html
...
                <main>
                    <article>
                        <figure class="hero">
                            <img src="https://picsum.photos/1200/440/?image=201" alt="A laptop with a mouse on a desk and a pair of glasses."/>
                            <figcaption>
                                The figure image caption
                            </figcaption>
                        </figure>
                        <div class="responsive-vid">
                        <video src="https://www.w3schools.com/html/mov_bbb.mp4" controls autoplay muted loop preload width="600" height="350">
                    </article>
                </main>
...
```

![](https://i.imgur.com/fPUE8l5.png)

### advanced video

```html
...
                        <div class="responsive-vid">
                            <video controls autoplay muted loop preload width="600" height="350">
                                <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4">
                                <source src="https://www.w3schools.com/html/mov_bbb.ogg" type="video/ogg">
                            </video>
                        </div>
                        <div class="responsive-vid">
                            <iframe width="600" height="350" src="https://scrimba.com"></iframe>
                        </div>
...
```
### lists (and navbar with the css file)
```css
...
    <body id="home" class="open-left">
        <div id="offcanvas-left" class="hide">
            <ul>
                <li><a href="#" >Item 1 </a></li>
                <li><a href="#" >Item 1 </a></li>
                <li><a href="#" >Item 1 </a></li>
            </ul>
        </div>
        <div class="togglebar">
            <!-- adds the class of hide to .offcanvas.left -->
            <div class="toggle" onclick="toggleLeft()">
                <i class="fa fa-bars"></i>
            </div>
        </div>
        <div class="center">
            <header>
                <nav>
                    <ul>
                        <li><a href="#" >Item 1 </a></li>
                        <li><a href="#" >Item 1 </a></li>
                        <li><a href="#" >Item 1 </a></li>
                    </ul>
                </nav>
            </header>
...
```

![](https://i.imgur.com/TdOG1Sr.png)

### headings

```html
...
                <main>
                    <article>
                        <figure class="hero">
                            <img src="https://picsum.photos/1200/440/?image=201" alt="A laptop with a mouse on a desk and a pair of glasses."/>
                            <figcaption>
                                Learning HTML
                            </figcaption>
                        </figure>
                        <h1>This is the most important heading!</h1>
                        <h6>This is the least important heading!</h6>
                    </article>
                </main>
...
```

![](https://i.imgur.com/vURJ4St.png)


### HTML paragraphs and text formatting

```html
...                
               <main>
                    <article>
                        <figure class="hero">
                            <img src="https://picsum.photos/1200/440/?image=201" alt="A laptop with a mouse on a desk and a pair of glasses."/>
                            <figcaption>
                                <h1>Learning HTML</h1>
                            </figcaption>
                        </figure>
                        <h2 style="font-size: 2em">WHAT IS HTML?</h2>
                        <hr>
                        <p>
                            <b>Hypertext Markup Language (HTML)</b> is the standard markup language for creating web pages and web applications. With <i>Cascading Style Sheets (CSS)</i> and <em>JavaScript</em>, it forms a triad of <strong>cornerstone technologies</strong> for the World Wide Web. 
                            
                         </p>
                         </p>
                            Web browsers receive <mark>HTML documents</mark> from a web server or from local storage and render them into multimedia web pages. <a href="#">HTML describes</a> the structure of a web page semantically and originally included cues for the appearance of the document.
                        </p>
                        <p>
                        <blockquote cite="http://twitter.com">
                        "Every great developer you know got there by solving problems they were unqualified to solve until they actually did it." - Patrick McKenzie
                        </blockquote>
                        </p>
                    </article>
                </main>
...
```

![](https://i.imgur.com/jfDOnCT.png)

#### code format

```html
...
<pre>
                            /* css */
                            html,body {
                                padding: 0;
                                height: 100%;
                                margin: 0px;
                                overflow: hidden;
                            }
 </pre>
...
```

![](https://i.imgur.com/Gb4uJhX.png?1)

#### Superscript and subscript
You will occasionally need to use superscript and subscript when marking up items like dates, chemical formulae, and mathematical equations so they have the correct meaning. The \<sup\> and \<sub\> elements handle this job.

### tables
```html
...
                        <!-- Tables-->
                        <table class="styled">
                            <tr>
                                <th>Table Head</th>
                                <th>Table Head</th>
                                <th>Table Head</th>
                            </tr>
                            <tr>
                                <td>Table Data</td>
                                <td>Table Data</td>
                                <td>Table Data</td>
                            </tr>
                            <tr>
                                <td>Table Data</td>
                                <td>Table Data</td>
                                <td>Table Data</td>
                            </tr>
                            <tr>
                                <td>Table Data</td>
                                <td>Table Data</td>
                                <td>Table Data</td>
                            </tr>
                        </table>
...
```

![](https://i.imgur.com/R2ZgaZd.png)

#### Spanning  Columns
```html
...
<table class="styled">
                            <tr>
                                <th colspan="3">Spanning 3 Columns</th>
                            </tr>
                            <tr>
                                <td>Table Data</td>
                                <td>Table Data</td>
                                <td>Table Data</td>
                            </tr>
                            <tr>
                                <td>Table Data</td>
                                <td>Table Data</td>
                                <td>Table Data</td>
                            </tr>
                            <tr>
                                <td>Table Data</td>
                                <td>Table Data</td>
                                <td>Table Data</td>
                            </tr>
</table>
...
```
![](https://i.imgur.com/ElCStj1.png)

#### rowspan
```html
...
<table class="styled">
                            <tr>
                                <th colspan="3">Spanning 3 Columns</th>
                            </tr>
                            <tr>
                                <td rowspan="3">Table Data</td>
                                <td>Table Data</td>
                                <td>Table Data</td>
                            </tr>
                            <tr>
                                <!-- rowspan -->
                                <td>Table Data</td>
                                <td>Table Data</td>
                            </tr>
                            <tr>
                                <!-- rowspan -->
                                <td>Table Data</td>
                                <td>Table Data</td>
                            </tr>
</table>
...
```

![](https://i.imgur.com/o2OIvhe.png)

### table elements
```html
...
<table class="styled">
                            <thead>
                                <tr>
                                    <th>First Name</th>
                                    <th>Last Name</th>
                                    <th>Email</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <td>John</td>
                                    <td>Doe</td>
                                    <td>Johnny.doe@gmail.com</td>
                                </tr>
                                <tr>
                                    <td>Jane</td>
                                    <td>Doe</td>
                                    <td>i_heart_johnny@gmail.com</td>
                                </tr>
                            </tbody>
                            <tfoot>
                            </tfoot>
</table>
...
```
#### col style
```html
...
<table class="styled">
                            <thead>
                                <tr>
                                    <th>First Name</th>
                                    <th>Last Name</th>
                                    <th>Email</th>
                                </tr>
                            </thead>
                            <tbody>
                                <colgroup>
                                    <col style="background-color: #f4e767;">
                                </colgroup>
                                <colgroup>
                                    <col style="background-color: blueviolet;">
                                </colgroup>
                                <tr>
                                    <td>John</td>
                                    <td>Doe</td>
                                    <td>Johnny.doe@gmail.com</td>
                                </tr>
                                <tr>
                                    <td>Jane</td>
                                    <td>Doe</td>
                                    <td>i_heart_johnny@gmail.com</td>
                                </tr>
                            </tbody>
</table>
...
```
![](https://i.imgur.com/iCOPk9y.png)

### links
```html
...
  <ul>
                        <li><a href="#top"> Top </a></li>
                        <li><a href="#quote"> Quote </a></li>
                        <li><a href="#contact"> Contact Us </a></li>
                        <li><a href="next.html"> Next Page </a></li>
  </ul>
...
```
#### add title to link
```html

<p>I'm creating a link to
<a href="https://www.mozilla.org/en-US/"
   title="The best place to find more information about Mozilla's
          mission and how to contribute">the Mozilla homepage</a>.
</p>

```
#### link to an element with a specified id within the page 

```
<a href="#1">chapter 2</a> 

...

<a href="#1">chapter 2</a> 

```
### forms and inputs
```html
...
<section>
                        <form action="/action_page.php">
                            <legend><b>Contact Us</b></legend>
                            <input type="text" name="fullname" placeholder="Full name">
                            <input type="text" name="email" placeholder="Email">
                            <textarea name="msg" placeholder="Write message here"></textarea>
                            <input type="submit" value="Submit">
                        </form>
</section>
...
```
![](https://i.imgur.com/2aoKhWB.png)

[color picker](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/color)

[color codes](https://htmlcolorcodes.com/)

**sources:**

* code onscreen while you learn from [Scrimba HTML 5 tutorial](https://scrimba.com/p/pZaVfV/cQr3mfM)

* [w3school](https://www.w3schools.com/html/)

* [mdn](https://developer.mozilla.org/en-US/docs/Learn/HTML)




