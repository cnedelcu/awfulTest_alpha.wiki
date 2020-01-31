### html default template with Hello World
```html 

<!DOCTYPE html>
<html>
    <head>
        <title>Learning HTML</title>
        <meta charset="UTF-8">
        <meta name="desctiption" content="My first HTML website">
        <meta name="viewport" content="width=device-width, intial-scale=1.0">
        <link rel="stylesheet" href="index.css">
        <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.0.6/css/all.css"
    </head>
    <body>
        <h1 id="h1">Hello World!</h1>   
        <script src="index.js"></script>
    </body>
</html>
```

### Elements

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
                Navi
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

![](https://i.imgur.com/02vUkWM.png)

### with css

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
                        <figure cla>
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

[link to the index.css](https://github.com/cnedelcu/testing1234/blob/master/indexcss.md)

![](https://i.imgur.com/8db7Trm.png)

### embeded video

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
                        <div class="responsive-vid">
                        <video src="https://www.w3schools.com/html/mov_bbb.mp4" controls autoplay muted loop preload width="600" height="350">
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

![](https://i.imgur.com/oJ9mPb7.png)
advanced video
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
                        <div class="responsive-vid">
                            <video controls autoplay muted loop preload width="600" height="350">
                                <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4">
                                <source src="https://www.w3schools.com/html/mov_bbb.ogg" type="video/ogg">
                            </video>
                        </div>
                        <div class="responsive-vid">
                            <iframe width="600" height="350" src="https://scrimba.com"></iframe>
                        </div>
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
lists (and navbar)
```css
<!DOCTYPE html>
<html lang="en-US">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <!--  <link rel="stylesheet" type="text/css" href="index.css"> -->
    </head>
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
            <section>
                <main>
                    <article>
                        <!-- <figure class="hero">
                            <img src="https://picsum.photos/1200/440/?image=201" alt="A laptop with a mouse on a desk and a pair of glasses."/>
                            <figcaption>
                                The figure image caption
                            </figcaption>
                        </figure>
                         -->
                    </article>
                </main>
            </section>          
            <footer>
            </footer>
        </div>
        <script type="text/javascript" src="index.js"></script>
    </body>
</html>
```

![](https://i.imgur.com/Cz31DBw.png)