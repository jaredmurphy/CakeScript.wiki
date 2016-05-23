### Array.last();

* array.last() takes an array and returns the last item in the array
* the following code creates the prototype method:
```javascript
Array.prototype.last = function() {
  var length = this.length;
  return this[length -1];
}

var arr = [1, 2, 3, 4, 5];
arr.last();
=> 5
```

### Array.sample();

* array.sample() takes an array and returns a random item in the array
* the following code creates the prototype method:
```javascript
Array.prototype.sample = function() {
  var length = this.length;
  var randomIndex = Math.floor(Math.random() * length + 0);
  return this[randomIndex];
}

var arr = [1, 2, 3, 4, 5];
arr.sample();
=> 3
```

### Array.shuffle();

* array.shuffle() takes an array and returns the array in a randomly scrambled order
* the following code creates this prototype method
```javascript
Array.prototype.shuffle = function() {
  for (var i = this.length-1; i > 0; i--) {
    var j = Math.floor(Math.random() * (i + 1));
    var temp = this[i];
    this[i] = this[j];
    this[j] = temp;
  }
  return this;
}

var arr = [1, 2, 3, 4, 5]
arr.shuffle();
=> [5, 3, 1, 4, 2]
```

### Array.zip();
* array.zip() takes one parameter - an array of equal length to the array calling the method, and combines them into a hash as key-value pairs
* will console log an error if the two arrays are not equal lengths
* the following code creates this prototype method
```javascript
Array.prototype.zip = function(values) {
  hashName = {};
  if (this.length !== values.length) {
    console.log("Error! ARRAYS NOT NOT EQUAL LENGTHS");
  } else {
    for (var i = 0; i < this.length; i++) {
      hashName[this[i]] = values[i];
    }
    return hashName;
  }
}

var a = ['a', 'b', 'c', 'd', 'e'];
var b = ['one', 'two', 'three', 'four', 'five'];
var hashling = a.zip(b);
=> Object {'a': 'one', 'b': 'two', 'c': 'three', 'd': 'four', 'e': 'five'}