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