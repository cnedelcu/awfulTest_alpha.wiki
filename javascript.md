## sources: 


[Programming with Mosh](https://www.youtube.com/watch?v=W6NZfCO5SIk&list=WL&index=2&t=0s)


https://eloquentjavascript.net/

javascript.info

code combat

https://www.kindsonthegenius.com/

* use VSC

   * live server plugin

html with JS

```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
<body>
    //comment
    <script>console.log('hello world')</script>
</body>
</html>

```

separation of concerns

```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
<body>
    //comment
    <script src="index.js">console.log('hello world')</script>
</body>
</html>
```

index.js
```js
console.log('hello world')
```

* variable

let best practise
no reserved keywords
meaningful words
can't start with a number
can't contain space or hyphen
camel notaton
const if you dont need to reasign a variable
primitives vs reference types

primitives: string, number, boolean, undefined, null

hard to understand: Curying, clousers, this keyword, eventloop.