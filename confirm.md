## How to realize a confirmation popin

In order to create a confirm popup, you have to use the `messageHelper` from the Framework.
 
```javascript
Fmk.Helpers.messageHelper
           .confirm("message.key")
           .then(
             function(success){console.info("OK", success)},
             function(err){console.error('error', err)}
);
```