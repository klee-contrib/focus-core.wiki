# Example of a search action between the client and the API

The scope is not passed in time variable in the body of the request. It is now specified through the url of the request. For example :

+ ------ + ---------------------------------------------------------- +
| ALL    + POST /common/search                        
+ ------ + ---------------------------------------------------------- +
| MOVIE  + POST /movie/search                        
+ ------ + ---------------------------------------------------------- +
| PERSON + POST /person/search                        
+ ------ + ---------------------------------------------------------- +

## Unscoped search

Unscope search ("ALL" scope) should call a

Request :
``` javascript
{
    criteria: {
        query: 'test',
        scope: 'ALL'
    },
    facets: {},
    group: 'FCT_SCOPE'
}
```

Response :
``` javascript
{
    groups: {
        'Movies': [ ...movies... ],
        'People': [ ...people... ]
    },
    facets: {
        FCT_SCOPE : {
            'Movies' : 475,
            'People': 136
        }
    },
    totalCount: 611 // 475+136
}
```

## Scoped search

Request :
``` javascript
{
    criteria: {
        query: 'test',
        scope: 'PEOPLE'
    },
    facets: {},
    group: ''
}
```

Response :
``` javascript
{
    list: [ ...people... ],
    facets: {
        'FCT_PEOPLE_TITLE': {
            'f': 200,
            'm': 275
        },
        'FCT_PEOPLE_PROFESSION': {
            'composer': 46,
            'actor': 355,
            'producer': 74
        }
    },
    totalCount: 475   
}
```

## Scoped search with grouping

Request :
``` javascript
{
    criteria: {
        query: 'test',
        scope: 'PEOPLE'
    },
    facets: {},
    group: 'FCT_PEOPLE_PROFESSION'
}
```

Response :
``` javascript
{
    groups: {
        'composer': [ ...composers... ],
        'actor': [ ...actors... ],
        'producer': [ ...producers... ]
    },
    facets: {
        'FCT_PEOPLE_TITLE': {
            'f': 200,
            'm': 275
        },
        'FCT_PEOPLE_PROFESSION': {
            'composer': 46,
            'actor': 355,
            'producer': 74
        }
    }
    totalCount: 475
}
```

## Faceted search

Request :
``` javascript
{
    criteria: {
        query: 'test',
        scope: 'PEOPLE'
    },
    facets: [
        { 
            key: 'FCT_PEOPLE_GENDER',
            value: 'female'
        }
    ],
    group: ''
}
```

## URL parameters

Those parameters are transmitted using query parameters :
  * `sortFieldName` 
    * sort field name
  * `sortDesc`
    * `true` for descending order
    * `false` for ascending order
  * `skip`
    * number of items to skip (used for pagination)

## Service

The service expected by the `AdvancedSearch` component must have this structure :

```javascript
const service = {
    scoped(config) {
        /* config.urlData : URL parameters */
        /* config.data : message body */
    },
    unscoped(config) {
        /* config.urlData : URL parameters */
        /* config.data : message body */
    }
}
```