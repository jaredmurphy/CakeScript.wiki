## Gravy Object Methods

### Object.size();

* object.size() returns the length of the hash
* the following code creates the prototype method:
```javascript
Object.prototype.size = function() {
  var size = 0;
  for (var key in this) {
    if (this.hasOwnProperty(key)) {
      size++;
    }
  }
  return size;
}

var hashling = {"Vans": "shoes", "vans": "cars", "Van": "Halen"};
hashling.size();
=> 3
```

### Object.unZip();

* object.unZip() returns an array of the keys and an array of the values - both nested in an array
* the following code creates the prototype method:
```javascript
Object.prototype.unZip = function() {
  var keysArray = [];
  var valuesArray = [];
  for (var key in this) {
    if (key === "unZip") {
      break;
    } else {
      keysArray.push(key);
      valuesArray.push(this[key]);
    }
  }
  return [keysArray, valuesArray];
};


var hashling = {"Vans": "shoes", "vans": "cars", "Van": "Halen"};
hashling.unZip();
=> [["Vans", "vans", "Van"], ["shoes", "cars", "Halen"]]
```