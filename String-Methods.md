## String.reverse();
* string.reverse() takes a string and returns it with each letter reversed
* the following code creates the prototype method:
```javascript
  String.prototype.reverse = function () {
    return this.split('').reverse().join('');
  }

var str = "Tacocat!"
str.reverse();
=> "!tacocaT"
```