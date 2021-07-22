# Design Principle
The Generic Ecommerce system was design to have each component relatively agnostic of the other elements, and each piece you can overwrite and adjust.

On the client side of things, Generic Ecommerce contains various repository classes ([ecommerce.min.js](https://github.com/HBSTech/GenericEcommerce/blob/master/wwwroot/js/ecommerce.min.js)) that are exposed through the `InitializeEcommerceService(type)` method.

Then it has the [ecommerceEvents.js](https://github.com/HBSTech/GenericEcommerce/blob/master/wwwroot/js/ecommerceEvents.js) file which bridges the HTML and user interactions and executes logic on the various repositories.  It does this through a combination of direct calls, and events/triggers on the document.body.  Many of the events or actions called back have event hooks attached to perform your own custom handling of these interactions.

You can customize either of these files, although the `ecommerceEvents.js` is the only one you may want to overwrite your logic.
