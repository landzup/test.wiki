Unit test to measure performance of "in" operator against scope resolution operator, to check for a property in an object.

    var start = (new Date()).getTime(),
        i, cycles = 1000000;

    for (i = 0; i < cycles; ++i) {
        ('name' in window);
    }

    
    var end = (new Date()).getTime();
    
    console.log('IN performance: ' + (end - start));
    
    
    var start = (new Date()).getTime(),
        i, cycles = 1000000;
    
    for (i = 0; i < cycles; ++i) {
    	(window.name);
    }
    
    var end = (new Date()).getTime();
    console.log('SCOPE RESOLUTION OPERATOR performance: ' + (end - start));


70 msec vs 220 msec

IN wins roughly.
