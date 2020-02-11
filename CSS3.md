## [CSS](https://www.w3schools.com/whatis/whatis_css.asp) stands for Cascading Style Sheets.

CSS describes how HTML elements are to be displayed.


## Important concepts: Inheritance, the Cascade, and Specificity

Stylesheets **CASCADE** — at a very simple level this means that the order of CSS rules matter; 

When two rules apply that have equal **SPECIFICITY** the one that comes **last in the CSS** is the one that will be used. Every selector has its place in the specificity hierarchy. 


There are four categories which define the specificity level of a selectors:

* Inline styles - An inline style is attached directly to the element to be styled. Example: \<h1 style="color: #ffffff;"\>.

* IDs - An ID is a unique identifier for the page elements, such as #navbar.

* Classes, attributes and pseudo-classes - This category includes .classes, [attributes] and pseudo-classes such as :hover, :focus etc.

* Elements and pseudo-elements - This category includes element names and pseudo-elements, such as h1, div, :before and :after.

**INHERITANCE** also needs to be understood in this context — some CSS property values set on parent elements are inherited by their child elements, and some aren't.

For example, if you set a color and font-family on an element, every element inside it will also be styled with that color and font, unless you've applied different color and font values directly to them.

To calculate the specificity of a style, we’ll start at 0 for each rank. We can then increment the rank based on the selectors used to target the element. Here’s how our starting point looks:

![](https://i.imgur.com/oT2feb1.png) 

**Learn more about Specifity:**

[webdesign tutsplus](https://webdesign.tutsplus.com/tutorials/what-is-css-specificity--cms-34141)

[more about specificity](https://css-tricks.com/specifics-on-css-specificity/)

[CSS SPECIFICITY EXPLAINED](https://pawelgrzybek.com/css-specificity-explained/)

[video: CSS Specificity Explained | Selectors rules for classes, ids and elements](https://www.youtube.com/watch?v=Wuy-gfo3h00)

##  Style sheets 
CSS can either be attached as a separate document or embedded in the HTML document itself. There are three methods of including CSS in an HTML document:

**Inline styles** (not recommended) — Using the style attribute in the HTML start tag.
Inline styles are used to apply the unique style rules to an element by putting the CSS rules directly into the start tag. 

**Embedded styles** (not recommended) — Using the \<style\> element in the head section of a document.
Embedded style sheets are defined in the \<head\> section of an HTML document using the <style> element. 

**External style sheets** — Using the \<link\> element, pointing to an external CSS file.
An external style sheet is ideal when the style is applied to many pages of the website.
An external style sheet holds all the style rules in a separate document that you can link from any HTML file on your site. Importing External Style Sheets: @import rule is another way of loading an external style sheet. The @import statement instructs the browser to load an external style sheet and use its styles.

***
HTML file
```html
<html>
    <head>
        <link rel="stylesheet" href="style.css">
    </head>
    <body >
        <section>
            <h1>APPLYING STYLES</h1>
            <h3>Inline Styles</h3>
            <p>
            <p> Inline styles can be applied right on the elements where you want the styles applied. </p>
            <p>This method is discouraged, because it makes maintenance of code a nightmare</p>
            
            <h3>Internal Styles</h3>
            <p>Interal styles are applied within the html document in the head section</p>
            <p>This method should also be used sparingly, because it also makes the styles hard to maintain across multiple pages to keep your site consistent.</p>
            
            <h3>External Styles</h3>
            <p>It is best practice to keep your styles in an external stylesheet that can be referenced from all the pages of your site. This will keep your code in one place, and allows you to reuse your CSS, so you don't have duplicate code all over your pages.</p>
        </section>
    </body>
</html>
```
style.css file

```css

html, body {
    margin: 0;
    padding: 0;
}
body {
    background-color: black;
    color: white;
}
body {
    background-color: #bbb;
    color: black;
}
section {
    padding: 0 25px;
}
```
* external stylesheet is recomended over Embedded styles and inline styles

![](https://i.imgur.com/hCSh5iF.png)

***
#### [Selectors](https://www.tutorialrepublic.com/css-tutorial/css-selectors.php)

**A CSS rule have two main parts, a selector and one or more declarations.**
The selector specifies which element or elements in the HTML page the CSS rule applies to.

The universal selector, denoted by an asterisk (*), matches every single element on the page.
An element type selector matches all instances of the element in the document with the corresponding element type name.

* The id selector is used to define style rules for a single or unique element. The id selector is defined with a hash sign (#) immediately followed by the id value.

* The class selectors can be used to select any HTML element that has a class attribute. All the elements having that class will be formatted according to the defined rule. The class selector is defined with a period sign (.) immediately followed by the class value.

You can use these selectors when you need to select an element that is the descendant of another element, for example, if you want to target only those anchors that are contained within an unordered list, rather than targeting all anchor elements.

```css
ul.menu li a {
    text-decoration: none;
}
h1 em {
    color: green;
}
```
A child selector is used to select only those elements that are the direct children of some element.

A child selector is made up of two or more selectors separated by a greater than symbol (>). You can use this selector, for instance, to select the first level of list elements inside a nested list that has more than one level.

```css
ul > li {
    list-style: square;
}
ul > li ol {
    list-style: none;
}
```
The adjacent sibling selectors can be used to select sibling elements (i.e. elements at the same level). This selector has the syntax like: E1 + E2, where E2 is the target of the selector.
The selector h1 + p in the following example will select the \<p\> elements only if both the \<h1\> and \<p\> elements share the same parent in the document tree and \<h1\> is immediately precedes the \<p\> element. That means only those paragraphs that come immediately after each \<h1\> heading will have the associated style rules.

```css
h1 + p {
    color: blue;
    font-size: 18px;
}
ul.task + p {
    color: #f0f;
    text-indent: 30px;
}
```

The general sibling selector is similar to the adjacent sibling selector (E1 + E2), but it is less strict. A general sibling selector is made up of two simple selectors separated by the tilde (∼) character. It can be written like: E1 ∼ E2, where E2 is the target of the selector.
The selector h1 ∼ p in the example below will select all the \<p\> elements that preceded by the \<h1\> element, where all the elements share the same parent in the document tree.

Grouping Selectors
Often several selectors in a style sheet share the same style rules declarations. You can group them into a comma-separated list to minimize the code in your style sheet. It also prevents you from repeating the same style rules over and over again. 
***

#### [CSS color](https://www.tutorialrepublic.com/css-tutorial/css-color.php)

Colors in CSS most often specified in the following formats:

a color name - like "red"
a HEX value - like "#ff0000"
an RGB value - like "rgb(255, 0, 0)"
transparency - background-color: "rgba(255,0,0,.5)"

ONLINE COLOR TOOLS: 
    https://htmlcolorcodes.com/
    https://coolors.co  

```css
h1 {
    color: red;
}
p {
    color: #00ff00;
}

#color{
    color: rgb(0, 255, 0);
}
```

[CSS Background](https://www.tutorialrepublic.com/css-tutorial/css-background.php)

The background properties are background-color, background-image, background-repeat, background-attachment and background-position.

```css

body {
    background-color: #f0e68c;
}
```

Background Shorthand Property
As you can see in the examples above, there are many properties to consider when dealing with the backgrounds. However, it is also possible to specify all these properties in one single property to shorten the code or avoid extra typing. This is called a shorthand property.

The background property is a shorthand property for setting all the individual background properties, i.e., background-color, background-image, background-repeat, background-attachment and the background-position property at once.
```css
body {
    background-color: #f0e68c;
    background-image: url("images/smiley.png");
    background-repeat: no-repeat;
    background-attachment: fixed;
    background-position: 250px 25px;
}
```
into this
```css
body {
    background: #f0e68c url("images/smiley.png") no-repeat fixed 250px 25px;
}
```
[CSS Fonts](https://www.tutorialrepublic.com/css-tutorial/css-fonts.php)

Font Properties:font-family, font-style, font-weight, font-size, and font-variant
Font Family:serif, sans-serif, monospace, cursive and fantasy

```css
body {
    font-family: Arial, Helvetica, sans-serif;
}
```
The font-style property is used to set the font face style for the text content of an element.

The font style can be normal, italic or oblique. The default value is normal.

Setting the font size in pixel values (e.g. 14px, 16px, etc.) is a good choice when you need the pixel accuracy. Pixel is an absolute unit of measurement which specifies a fixed length.
Defining the font sizes in pixel is not considered very accessible, because the user cannot change the font size from the browser settings.

The em unit refers to the font size of the parent element. When defining the font-size property, 1em is equal to the size of the font that applies to the parent of the element.

So, if you set a font-size of 20px on the body element, then 1em = 20px and 2em = 40px.

However, if you haven't set the font size anywhere on the page, then it is the browser default, which is normally 16px. Therefore, by default 1em = 16px, and 2em = 32px.

As you've observed in the above example the calculation of em values doesn't look straightforward. To simplify this, a popular technique is to set the font-size for the body element to 62.5% (that is 62.5% of the default 16px), which equates to 10px, or 0.625em.
To make things even more simpler CSS3 has introduced rem unit (short for "root em") which is always relative to the font-size of the root element (html), regardless of where the element lies in the document (unlike em which is relative to parent element's font size).

This means that 1rem is equivalent to the font size of the html element, which is 16px by default in most browsers. 

The font sizes can be specified using viewport units such as vw or vh.

Viewport units refer to a percentage of the browser's viewport dimensions, where 1vw = 1% of viewport width, and 1vh = 1% of viewport height. Hence, if the viewport is 1600px wide, 1vw is 16px.

[CSS Text](https://www.tutorialrepublic.com/css-tutorial/css-text.php)

Text color is defined by the CSS color property

The text-align property is used to set the horizontal alignment of a text

Possible values for this property are: left, right, center, justify, and inherit

The text-decoration property is used to set or remove decorations from text

Possible values of this property are: none, underline, overline, line-through, blink and inherit

The text-transform property is used to set the cases for a text.

It can be used to set the element's text content into uppercase or lowercase letters, or capitalize the first letter of each word. Possible values for the text-transform property are: none, capitalize, uppercase, lowercase and inherit

The text-indent property is used to set the indentation of the first line of text of an element. Possible values for the text-indent property are: percentage (%), length (specifying indent space) or inherit.

The word-spacing property used to sets the spacing between the words.

Word spacing can be affected by text justification. See the text-align property.
When whitespace is preserved all space characters are affected by the word spacing. See the CSS white-space property.
Possible values for the word-spacing property are: length (specifying the space to be inserted between words), normal and inherit.

The letter-spacing property is used to set extra spacing between the characters of text.

Possible values for this property are: length (specifying the extra space to be inserted between characters in addition to the default inter-character space), normal and inherit.

The line-height property defines height (also called leading) of a line of text.
Possible values for this property are: percentage (%), length, number, normal and inherit.

A link has four different states — link, visited, active and hover. These four states of a link or hyperlink can be styled differently through CSS properties using the pseudo-classes of anchor element, depending on what state they are in

The text-decoration CSS property is generally used to remove the default underlines from links


***


#### inline elements & block level elements:

HTML:
```html
<html>
    <head>
        <link rel="stylesheet" href="instructor.css">
        <link rel="stylesheet" href="index.css">
    </head>
    <body>
        <section id="inline">
            <span>inline</span>
            <a>inline</a>
            <b>inline</b>
            <em>inline</em>
        </section>
        <section id="block">
            <div>block</div>
            <nav>nav</nav>
            <aside>main</aside>
            <main>main</main>
        </section>
    </body>
</html>
```
CSS:
```css
#inline * {
    width: 200px;
    height: 100px;
}
#block * {
}
```

![](https://i.imgur.com/uelqjui.png)

new CSS:
```css
#inline * {
    width: 200px;
    height: 100px;
}
#block * {
    width: 100px;
    height: 100px;
}
```

![](https://i.imgur.com/lxDD58Z.png)


***


### [Box Model](https://www.tutorialrepublic.com/css-tutorial/css-box-model.php)

![](https://www.tutorialrepublic.com/lib/images/css-box-model.jpg)

Every element that can be displayed is comprised of one or more rectangular boxes. CSS box model typically describes how these rectangular boxes are laid out on a web page.

Usually, when you set the width and height of an element using the CSS width and height properties, in reality, you are only setting the width and height of the content area of an element.

**Total Width** -properties: width + padding-left + padding-right + border-left + border-right + margin-left + margin-right
**Total Height** -height + padding-top + padding-bottom + border-top + border-bottom + margin-top + margin-bottom.

Many **CSS properties** take "length" values, such as** width, margin, padding, font-size**.

The **CSS margin** properties allow you to set the margins around the sides of an element's box. The margins do not have a background-color, it is completely transparent.

You can easily specify the different **margins** for the different sides of an element such as **top, right, bottom or left** side using the CSS individual margin property.

The **margin** property is a **shorthand** property to avoid setting **margin** of each side separately: **margin-top, margin-right, margin-bottom and margin-left**:

```css
h1 {
    margin: 0 10px;
}
p {
    margin: 25px 50px 75px 100px;
}
```
The CSS **padding** properties allow you to set the padding area for an element that separates its border from its content. The **padding** is affected by the background-color of the box.

You can easily specify the different **paddings** for the different sides of an element such as top, right, bottom or left side using the CSS individual padding property.

The **padding** property is a shorthand property to avoid setting padding for each side of an element separately i.e. **padding-top, padding-right, padding-bottom, padding-left**.

The CSS **border** properties allow you to define the border area of a box. The border can either be a predefined style like, solid line, double line, dotted line

The **border-style** property may take one of the following values: none, hidden, dashed, dotted, double, groove, inset, outset, ridge and solid.

The **border-color** property specify the color of a box's border. This is also a shorthand property for setting the color of all the four sides of an element's border.

The **border CSS property** is a **shorthand property** for setting one or more of the individual border properties border-style, border-width and border-color in a single rule.


***


A **modal** is a dialog box/popup window that is displayed on top of the current page.

example [Codepen](https://codepen.io/timothylong/pen/HhAer)


***


[Pseudo-elements](https://www.tutorialrepublic.com/css-tutorial/css-pseudo-elements.php)

The CSS pseudo-elements is a ways to style elements of the document that weren't explicitly defined by a position in the document tree.

The CSS pseudo-elements allow you to style the elements or parts of the elements without adding any IDs or classes to them.

It will be really helpful in the situations when you just want to style the first letter of a paragraph to create the drop cap effect or you want to insert some content before or after an element, etc. only through the style sheet.

CSS3 introduced a new double-colon (::) syntax for pseudo-elements to distinguish between them and pseudo-classes. The new syntax of the pseudo-element can be given with:

```
selector:pseudo-class { property: value; }
```

The ::first-letter pseudo-element is used to add a special style to the first letter of the first line of a text.

The ::before and ::after pseudo-elements can be used to insert generated content either before or after an element's content. The content CSS property is used in conjunction with these pseudo-elements, to insert the generated content.

```css

a:link {
    color: blue;
}
a:visited {
    text-decoration: none;
}

```

Generally we need to style only a certain paragraph of text or other block-level elements with these pseudo-elements. That's where declaring a class to the pseudo-element comes into play. The pseudo-elements can be combined with the CSS classes to produce the effect particularly for the elements having that class.

The style rules in the following example will display the first letter of all paragraphs with the class="article", in green and size of xx-large.

```css
p.article::first-letter {
    color: #00ff00;
    font-size: xx-large;
}
```

[CSS Pseudo-classes](https://www.tutorialrepublic.com/css-tutorial/css-pseudo-classes.php)

A CSS pseudo-class selector matches components based on an additional condition and not necessarily defined by the document tree.

The CSS pseudo-classes allow you to style the dynamic states of an element such as hover, active and focus state, as well as elements that are existing in the document tree but can't be targeted via the use of other selectors without adding any IDs or classes to them, for example, targeting the first or last child elements.

A pseudo-class starts with a colon (:). Its syntax can be given with:

```selector:pseudo-class { property: value; }```

Using anchor pseudo-classes links can be displayed in different ways:

```css
a:hover {
    color: red;
}
a:active {
    color: gray;
}
a:focus {
    color: yellow;
}
```

The :first-child pseudo-class matches an element that is the first child element of some other element.

The :last-child pseudo-class matches an element that is the last child element of some other element.

The CSS3 introduces a new :nth-child pseudo-class that allows you to target one or more specific children of a given parent element. The basic syntax of this selector can be given with :nth-child(N), where N is an argument, which can be a number, a keyword (even or odd), or an expression of the form xn+y where x and y are integers (e.g. 1n, 2n, 2n+1, …).

```css
table tr:nth-child(2n) td {
    background: #eee;
}
```
```
The language pseudo-class :lang allows constructing selectors based on the language setting for specific tags. The :lang pseudo-class in the example below defines the quotation marks for <q> elements that are explicitly given a language value of no.
```

Pseudo-classes can be combined with CSS classes.

The link with class="red", in the example below will be displayed in red.

```css
a.red:link {    /* style rule */
    color: #ff0000;
}
<a class="red" href="#">Click me</a>    /* HTML code snippet */
```

***

[](https://www.tutorialrepublic.com/css-tutorial/css-margin.php)

[](https://www.tutorialrepublic.com/css-tutorial/css-padding.php)

[](https://www.tutorialrepublic.com/css-tutorial/css-border.php)


***
some awesome advanced tutorials from tutorialrepublic!

[css media types](https://www.tutorialrepublic.com/css-tutorial/css-media-types.php)

[css display](https://www.tutorialrepublic.com/css-tutorial/css-display.php)

[css aligment](https://www.tutorialrepublic.com/css-tutorial/css-alignment.php)

***

some advanced css3!

[variables](https://www.w3schools.com/css/css3_variables.asp)

[gradients](https://www.tutorialrepublic.com/css-tutorial/css3-gradients.php)

[box sizing](https://www.tutorialrepublic.com/css-tutorial/css3-box-sizing.php)

***

https://www.w3schools.com/howto/howto_css_login_form.asp

https://www.w3schools.com/css/css_positioning.asp

https://www.w3schools.com/css/css_dropdowns.asp

https://www.w3schools.com/howto/howto_css_dropdown.asp

https://www.w3schools.com/howto/howto_css_animate_buttons.asp

https://www.w3schools.com/howto/howto_css_parallax.asp

https://dev.to/alvaromontoro/drawing-homer-simpson-using-circles-in-css-4gc1

**sources:**

[the CSS roadmap](https://medium.com/free-code-camp/follow-these-steps-to-become-a-css-superstar-837cd6cb9b1a)

the BEST tutorial [republic css/css3](https://www.tutorialrepublic.com/css-tutorial/css-get-started.php)

Best [video tutorial](https://www.youtube.com/watch?v=1PnVor36_40) Web Dev Simplified

[MDN CSS](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks)

[w3schools CSS](https://www.w3schools.com/css/css_intro.asp)

code while learning on [scrimba](https://scrimba.com/g/gintrotocss)

[good examples](http://learnlayout.com/), a little outdated

more advanced [css-tricks almanac](https://css-tricks.com/almanac/)



