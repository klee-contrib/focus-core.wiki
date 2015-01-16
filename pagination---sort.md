## Collection

How to handle default sort on a list and the default name on the list.
```javascript
var CollectionCustom = Focus.Models.PaginationCollection.extend({
//Name for the export columns.
exportColumnLabels: {
  "propertyName": "translation.key"
}
//Default sort on fields 
sortField: { 
    field: "fieldName", 
    order: "asc" 
  };
})
```