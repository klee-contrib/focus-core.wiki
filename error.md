## Entity errors

Source: 
```javascript
{
  referentiel.user.name: "Pierre",
  referentiel.user.age: 27,
  referentiel.user.historicalList: {
    creates:[{"uuid_1": {"referentiel.historical.date": "2014-01-01"; "referentiel.historical.value":"24"}}, ...]
    updates:[{"uuid_2": {"referentiel.historical.date": "2013-01-01"; "referentiel.historical.value":"22"}}, ...]
 }
}
```
Errors: 

```javascript
{
  globalErrors: ["Potential errors"],
  "referentiel.user.name": 'The name is not valid.'
  "referentiel.user.historicalList":[{"uuid_1": {"referentiel.historical.value": "Invalid value"}}]
}
```

