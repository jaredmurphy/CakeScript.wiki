## Gravy Object Methods

### Object.size();

* object.size() returns the length of the hash
* this method is necessary for object.unZip();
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