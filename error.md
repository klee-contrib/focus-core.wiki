## Entity errors

Source: 
```javascript
{
  name: "Pierre",
  age: 27
}
```
Errors: 

```javascript
{
  globalErrors: ["Potential errors"],
  fieldErrors: {
    name: 'The name is not valid.'
  }
}
```

## List errors

Source: 
```javascript
{
  creates:{
   "268c7d5c-b739-4d12-aa9e-8e8df238d606": {
    name: "Pierre",
    age: 27
  }
}
```
Errors: 

```javascript
{
  globalErrors: ["Potential errors"],
  objectFieldErrors: {
    "268c7d5c-b739-4d12-aa9e-8e8df238d606":{
      name: 'The name is not valid.'
    }
  }
}
```
## Composite errors

Source: 
```javascript
{
   contact": {
    name: "Pierre",
    age: 27
  }
}
```
Errors: 

```javascript
{
  globalErrors: ["Potential errors"],
  objectFieldErrors: {
    "contact":{
      name: 'The name is not valid.'
    }
  }
}
```
