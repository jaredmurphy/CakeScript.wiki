## Gravy Array Methods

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