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
```