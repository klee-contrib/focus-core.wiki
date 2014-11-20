# Cross-cutting concerns implementation with AOP

## Motivation

## AOP

### Introduction

AOP stands for [Aspect Oriented Programmation](http://en.wikipedia.org/wiki/Aspect-oriented_programming). It's a strategy of changing code behaviour in a post-processing step of the code (like compilation or post-compilation for a compiled language).

The injected behaviour (for instance logging) is called an 'advice'. 
The injected point (where in the mode the behaviour is added) is called a 'pointcut'. 
The action of injecting the advice at a pointcut is called 'weaving'.

### AOP in Javascript

In compiled languages, weaving requires specific tools and time-consuming processes.

On the contrary, Javascript is a dynamically typed language which natively allows code change at runtime.

AOP can be done manually in Javascript, but libraries exists to help us :
* [Backbone.Advice](https://github.com/rhysbrettbowen/Backbone.Advice)
* [meld](https://github.com/cujojs/meld)
* [AOP.js](http://mulli.nu/2010/05/07/aop-js.html)
* [You Are 'Da Chef](https://github.com/raganwald/YouAreDaChef)

## Implementation with Backbone.Advice

### Obtaining the modules list

See this wiki page to understand how to obtains the CommonJS modules list of our SPA.

In the init method of our SPA, we give the modules list to a specific aspects module which will handle the weaving.

```javascript
    var aspects = require('./aspects');

    var initialize = {

        init: function init(moduleList) {
            $(function () {

                /* Weaving */
                aspects.weave(moduleList);

                /* ... */

                /* Initialize application. */
                application.initialize();
            });
        }
    };

    module.exports = initialize;
```

### Weaving

This is the aspects modules of the SPA :

```javascript
    /* Logger */
    var logView = require('../loggers/Spa.View');
    var logModel = require('../loggers/Spa.Model')
    var logApplication = require('../loggers/Spa.Application');

    // Add the mixin capability (may already done)
    Backbone.Advice.addMixin(Backbone.View);

    /* Log advice factory. */
    function createLogAdvice(options, funcName) {
        return function (orig) {
            /* Start watch */
            var start = new Date();
            /* Execute target function */
            var result = orig();
            /* Stop watch */
            var end = new Date();
            var timespanMs = end - start;
            /* Log function execution */
            options.log.debug(funcName + " " + options.moduleName + ' ' + timespanMs);
            /* Return function result. */
            return result;
        };
    }

    /* View aspect */
    var viewAspect = function (options) {
        this.around('initialize', createLogAdvice(options, 'initialize'));
        this.around('render', createLogAdvice(options, 'render'));
    };

    /* Model aspect */
    var modelAspect = function (options) {
        this.around('fetch', createLogAdvice(options, 'fetch'));
        this.around('save', createLogAdvice(options, 'save'));
    };

    var aspects = {

        /**
         * Weaves the advices on the commonJS module list.
         * @param moduleList CommonJS module name list.
         */
        weave: function (moduleList) {

            /* Log defined modules. */
            logApplication.info("Defined modules : " + moduleList.length);
            _.each(moduleList, function (moduleName) {
                logApplication.debug("Module " + moduleName);
            });

            /* View weaving */
            var regView = /^views\/.+View$/;
            _.each(moduleList, function (moduleName) {
                if (regView.test(moduleName)) {
                    /* Load module. */
                    var moduleContent = require('../' + moduleName);
                    /* Weave module*/
                    moduleContent.mixin([
                        viewAspect
                    ], {
                        log: logView,
                        moduleName: moduleName
                    });
                }
            });

            /* Model weaving */
            var regModel = /^models\/$/;
            _.each(moduleList, function (moduleName) {
                if (regModel.test(moduleName)) {
                    /* Load module. */
                    var moduleContent = require('../' + moduleName);
                    /* Weave module*/
                    moduleContent.mixin([
                        modelAspect
                    ], {
                        log: logModel,
                        moduleName: moduleName
                    });
                }
            });
        }
    }

    module.exports = aspects;
```

The module list is parse using regex on their name to finds the views and the models.

We use an ```around``` advice to mesure the execution time of a method, and then log the name of the method and the execution time.

Chrome console on a message search list :
```
08:14:35:531 Spa.Application DEBUG initialize views/message/messageRecherche/messageResults 0
08:14:35:539 Spa.Application DEBUG initialize views/message/messageRecherche/messageCriteria 10
08:14:35:555 Spa.Application DEBUG render views/message/messageRecherche/messageResults 1
08:14:35:557 Spa.Application DEBUG render views/message/messageRecherche/messageCriteria 14
08:14:35:565 Spa.Application DEBUG render views/message/messageRecherche/messageResults 1
08:14:35:566 Spa.Application DEBUG render views/message/messageRecherche/messageCriteria 5
08:14:35:578 Spa.Application DEBUG render views/message/messageRecherche/messageResults 4
```