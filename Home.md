Ever dreamt about playing with the DOM in a jQuery-like style, without having to import the whole library?

Here's what the solution allows: $ is an alias of document.querySelectorAll, as well as other methods are also available on Element and NodeList instances.
```javascript
$('html body > div').on('click', function(e) {
    this.click = this.click ? this.click++ : 1;
    console.log('Clicking ' + e.target.nodeName);
});
   
var $divs = $('div');
console.log($divs.length + ' DIVs found'); // number of matches
$divs[0] // returns the first element, no matter if the selection is single or multiple
```
Sample HTML document to test DOM basic API:
```html
<!doctype HTML>
<html>
    <head>
        <title>Plug test</title>
        <meta http-equiv="content-type" content="text/html; charset=utf-8" />
    </head>
    <body>
        <div id="main">
        </div>
        
        <div id="some">
            <a href="#">link</a>
        </div>
    </body>
</html>
```

```javascript
$div = $('div'); // two DIVs found, so it is a NodeList instance
$div.length === 2; // true

$a = $('a'); // one element found, so it is an Element instance
$a.length === 1; // true

$p = $('p'); // no element found, empty NodeList
```
