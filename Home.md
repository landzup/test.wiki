Welcome to the test wiki!

    $('html body > div').on('click', function(e) {
    	console.log('click ' + e.target.nodeName);
    });
    
    var $divs = $('div');
    $divs.length // number of matches
    $divs[0] // returns the first element, no matter if the selection is single or multiple
`
