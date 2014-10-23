In order to write you first page, you have two options: use the page (generator)[https://github.com/KleeGroup/focus-generator] or write a page on your own.
This tutorial will follow the rules describe [here](rules)
The use case is what follows: **I want to display/edit a contact page in my application**.

## On your own

### Your page needs a route inside a router

In the `app/routers/{yourRouterNameFile}`, you have to write a new route.
```javascript
//Dependencies.
var Router = Fmk.Helpers.Router;
var application = require('../application');
var NotImplementedException = Fmk.Helpers.CustomExceptions.NotImplementedException;
/**
 * Router dealing with the modul contact.
 * @module  'app/router/contact'
 */
module.exports = Router.extend({
  /**
   * Routes du module messgae.
   * @type {Object}
   */
  routes: {
    'contact': 'contactRecherche',
    'contact/:contactId': 'contactDetail',
    'contact/:contactId/message': 'contactMessages',
    'contact/:contactId/message/:messageId': 'contactMessage'
  },
  /**
   * Route dealing with the contact detail.
   * @return {[type]} [description]
   */
  contactDetail: function contactDetailRoute(contactId) {
      throw new NotImplementedException("contactDetailRoute");
    }));
  }
});
```

## Using the generator