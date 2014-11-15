## LocalStorage

### Vanilla JS (standard js)

```javascript
localstorage.setItem("key", JSON.stringify({firstName: "Pierre", lastName: "Besson"})); //Save the object in the localStorage.
localstorage.getItem("key") // return 
//In order to have the real object

JSON.parse(localstorage.getItem("key")); //Return {firstName: "Pierre", lastName: "Besson"}
```