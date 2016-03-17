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

### Object.sortingHat(key);

* object.sortingHat(key) takes in an object and a key parameter, and returns the object sorted by the key parameter in an array
* the following code creates the prototype method:
```javascript
 Object.prototype.sortingHat = function(key) {
   var arr = [];
   for (var i in this) {
     if (this.hasOwnProperty(i)) {
       for (var j in this[i]) {
         if (this[i].hasOwnProperty(j)) {
           if (j === key) {
             arr.push(this[i]);
           }
         }
       }
     }
   }
   return arr.sort(function(a,b){
     if (a[key] < b[key]) return -1;
     if (a[key] > b[key]) return 1;
     return 0;
   });
 };

var hashling = {"students": [
                             {fname: "Chris", lname: "Booras", age: "26", favLang: "Javascript"}, 
                             {fname: "Jason", lname: "Mahr", age: "30", favLang: "PHP"}
                            ], 
                "instructors": [{ 
                             fname: "John", lname: "Mytko", age: "29", favLang: "CSS"}, 
                             {fname: "Bryan", lname: "Bell", age: "33", favLang: "Rust"}
                ]};

hashling.instructors.sortingHat('lname');
=> [{fname: "Bryan", lname: "Bell", age: "33", favLang: "Rust"}, 
    {fname: "John", lname: "Mytko", age: "29", favLang: "CSS"}]

hashling.instructors.sortingHat('age');
=> [{fname: "John", lname: "Mytko", age: "29", favLang: "CSS"},
    {fname: "Bryan", lname: "Bell", age: "33", favLang: "Rust"}]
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