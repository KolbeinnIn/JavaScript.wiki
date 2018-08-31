1. Undefined er data type og value, null er basically það sama.
2. "use strict" setur javascript í strict mode og sýnir alla errors í stað þess að sumir errors eru silent.
3.  let býr til local breytu á meðan var gerir global breytu.
4.
```Javascript
function fall(asd) {
    return asd;
}

var fall = function(asd) {
    return asd;
}

(function fall(asd) {
    return asd;
}
```
5. <span style="color:blue;">(</span>function() { alert('Hello World'); })(); 