
##  **Markdown** is another way to style text on the web 
* You control the display of the document 
* Formatting  words as bold or italic, adding images, and creating lists
* Mostly, Markdown is just regular text with a few non-alphabetic characters like # or *
* You can use Markdownon github for Gists, comments in Issues and Pull Requests, md or .markdown extension files

## _Syntax guide:_

* Fenced Code Blocks: use three backticks (```) on the lines before and after the code block

* Many Markdown processors support syntax highlighting for fenced code blocks. This feature allows you to add color highlighting for whatever language your code was written in. To add syntax highlighting, specify a language next to the backticks before the fenced code block. ex: ```html

```html
<html>
  <head>
    <title>HI</title>
  </head>
```

* #### Headings: 
To create a heading, add number signs (#) in front of a word or phrase. The number of number signs you use should correspond to the heading level. For example, to create a heading level three, use three number signs
***
* create a horizontal rule, use three or more asterisks (***), dashes (---), or underscores (___) on a line by themselves
***
* to `highlight text` use  ` before and after a word or phrase

* To *italicize* text, add one asterisk or underscore before and after a word or phrase: *

* To **bold** text, add two asterisks or underscores before and after a word or phrase: ** 

* To emphasize text with ***bold and italics*** at the same time, add three asterisks or underscores before and after a word or phrase:***

* Any word wrapped with two tildes (like ~~this~~) will appear crossed out

\* Escaping Characters
To display a literal character that would otherwise be used to format text in a Markdown document, add a backslash (\) in front of the character.

* Blockquote: add a > in front of a paragraph
>quote

To create an unordered list, add dashes (-), asterisks (*), or plus signs (+) in front of line items 

Indent one or more items to create a nested list

* First item
* Second item
* Third item
  * Indented item
  * Indented item
* Fourth item

Add Images: 

![](https://i.imgur.com/3J06ifl.png)


* Tables:


You can create tables with pipes | and hyphens -. Hyphens are used to create each column's header, while pipes separate each column. You must include a blank line before your table in order for it to correctly render

markdown:                                                      
![](https://i.imgur.com/azn103p.png)

rendered Output:

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |


* task Lists:

![](https://i.imgur.com/S7sdzTD.png)
- [x] @mentions, #refs, [links](), **formatting**, and <del>tags</del> supported
- [x] list syntax required (any unordered or ordered list supported)
- [x] this is a complete item
- [ ] this is an incomplete item

* notify users
Typing an @ symbol, followed by a username, will notify that person to come and view the comment. This is called an “@mention”, because you’re mentioning the individual. You can also @mention teams within an organization

To display a literal character that would otherwise be used to format text in a Markdown document, add a backslash (\) in front of the character.

* To create a link, enclose the link text in brackets (e.g., [wikipedia]) and then follow it immediately with the URL in parentheses

![](https://i.imgur.com/w7khmv9.png) 

Output: [wikipedia](https://www.wikipedia.org/)

***
References:


[guides github mastering markdown](https://guides.github.com/features/mastering-markdown/)


[help github tables](https://help.github.com/en/github/writing-on-github/organizing-information-with-tables)

[basic syntax basic-syntax](https://www.markdownguide.org/basic-syntax)

[emoji github](https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md)

have an emoji: :heart:



