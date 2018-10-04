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
})
```
5. fyrsti sviginn segir að þetta function keyrir bara einusinni, svigi 2 á að taka input en það er ekkert í þeim sviga, allt innan í slaufu svigunum er kóði sem á að keyra. alert sviginn inniheldur value sem á að skila í formi alert. seinasti sviginn keyrir functionið.<br>
```javascript
(function() { alert('Hello World'); })();
```
6.
```javascript
function bar() {
    return 3;
}
function bar() {
    return 8;
}
function foo() {
    return bar();
}
alert(foo());
```
***
7. for in skilar property af object<br>
for of er object-specific
***

8. 
```javascript
var test = [12, 929, 11, 3, 199, 1000, 7, 1, 24, 37, 4,
    19, 300, 3775, 299, 36, 209, 148, 169, 299,
    6, 109, 20, 58, 139, 59, 3, 1, 139
];

test.forEach(function(test){
    if (test % 3 === 0){
        test += 100
    }
    console.log(test)
});
```

9.
```javascript
var bills = [50.23, 19.12, 34.01,
    100.11, 12.15, 9.90, 29.11, 12.99,
    10.00, 99.22, 102.20, 100.10, 6.77, 2.22
];
var totals = bills.map(function(i){
    i *= 1.15;
    return Number(i.toFixed(2));
});
console.log(totals);

```
10. 
```javascript
var numbers = [
    [243, 12, 23, 12, 45, 45, 78, 66, 223, 3],
    [34, 2, 1, 553, 23, 4, 66, 23, 4, 55],
    [67, 56, 45, 553, 44, 55, 5, 428, 452, 3],
    [12, 31, 55, 445, 79, 44, 674, 224, 4, 21],
    [4, 2, 3, 52, 13, 51, 44, 1, 67, 5],
    [5, 65, 4, 5, 5, 6, 5, 43, 23, 4424],
    [74, 532, 6, 7, 35, 17, 89, 43, 43, 66],
    [53, 6, 89, 10, 23, 52, 111, 44, 109, 80],
    [67, 6, 53, 537, 2, 168, 16, 2, 1, 8],
    [76, 7, 9, 6, 3, 73, 77, 100, 56, 100]
];
for (let j in numbers){
    for (let i = 0; i < numbers.length; i++){
        if (numbers[j][i] % 2 === 0){
            numbers[j][i] = "even";
        }
        else {
            numbers[j][i] = "odd";
        }
    }
}
```
