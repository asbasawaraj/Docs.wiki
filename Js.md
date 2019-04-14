1. JS, CSS and HTML

* HTML = Content Layer

* CSS = Presentation Layer

* Javascript = Presentation Layer

2. How browser works
* Pulls down HTML from an address and indexes its content.
* Downloads CSS and Js files referenced in HTML.
* Runs Js to see if any HTML is changed.
* Applies CSS.
* Leaves Js running in the background

3. Javascript conforms to ECMAScript standard

4. Babel is a transpiler which converts new js(ES6) into old js (ES5.1)

5. jQuery = library of javascript functions
6. Js Frameworks = React, Angular JS and Vue.js are frontend application frameworks
7. Traditional frameworks generate the pages on the server and send them to browser whereas above-mentioned frameworks run in the browser and pull the data and hence are really fast
8. Node.js = Javascript runtime environment or platform which allows js to be used as a server-side programming language
9. Js is an interpreted language and not compiled
10. Cmd + opt + i or right click and ‘Inspect’ -> opens chrome dev tools
11. Cmd + opt + j -> opens console directly
12. The console is command line for browser
13. Type below in the console
```alert(“hello”)```
14. Type below in the console
```alert(5.5 + 4.5)```

15. Type below in the console
```var date = new Date()
alert("Today is " + date)
```
16. Type below in the console
```date = new Date()
document.body.innerHTML = "<h1> Today's date is " + date + "</h1>"
```

17. Type below in the console
```date = new Date()
document.body.innerHTML = "<h1> Today's date is " + date.getDate() + "/" + (date.getMonth() + 1 ) + "/" + date.getFullYear() + "</h1>"
```

18. Date is an object and getDate, getMonth and getFullYear are methods

19. The script tag can be placed inside head, inside body or after body tag.

20. If js needs to be executed before the contents are rendered, add it to the head and if it has to be executed after the page has been rendered add it after the body.

21. This code results in below error as browser renders the html file in the exact sequence and in th head when it finds reference to document.by it throws the error as it is yet to construct body element.

```
Uncaught TypeError: Cannot set property 'innerHTML' of null
    at index.html:10
```
```
<!DOCTYPE html>
<html lang="en-US">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>An empty page</title>
    <script>
    var date = new Date()
    document.body.innerHTML = "<h1>Todays date is " + date + "</h1>"
    </script>    
</head>

<body>

</body>

</html>
```

22. Large scripts or scripts used multiple places are placed in their own files.

Such js files need to be referenced in the html page with script tag as shown below
```
<script src="script.js">
</script>
```
23. When the browser encounters a script tag, it stops the rendering and downloads and executes the js file and then continues the rendering as the js may change the html/js it is about to render. This is called **JS render blocking** and it can slowdown the website significantly.

HTTP2 solves js render blocking problem by simaltanously downloading multiple assets.

24. Asynchronous js loading
```
<script src="script.js" async></script>
```
This load js file along side html is loaded. render blocking happens only when the js is ececuted.

25. Deferred js loading
```
<script src="script.js" defer></script>
```
This will defer the execution until the rendering of html is completed even if js is referenced in html.

26. js is case sensitive

27. camelCase is the convention
* variables start with lower case ``` var greenDuck;```
* Objects and class start with capital letter ```var date = new Date();```
* Constants are all-caps ```const = CONSTANTLYUPPERCASE;```
* Adding semi colon at the end of each line is a convention
* Use comments liberally
* Single line comment ```// this is a single line comment```
* Multiline comment 
```
/* This

is s multi line comment*/
```

 



