_TODO: This paragraph is incomplete - will be updated once time allows :)_

There are 4 levels where you can specify the configuration or settings for particular fields or whole veditable. These settings are overwritten by each other on specific order:
1. HTML-tag settings - specified directly in HTML tag, e.g. ```html<input type=text id=email veditable-ajax-url='/someurl/to/your/special/ajax/handler/for/emails'>```
2. Field configuration level - configuration stored on config object under Config.fields.[fieldname] level - below example will set different URL for AJAX handler only for email field:
```javascript
$('.veditable').veditable({
// ...
fields: {
   name: {
     AjaxUrl: '/someurl/to/your/special/ajax/handler/for/emails',
   },
},
// ...
});
3 . Fieldtype configuration level - configuration stored on config object under main level prefixed with fieldtype - below example will set different URL for AJAX handler for all text fields:
```javascript
$('.veditable').veditable({
 // ...
 textAjaxUrl: '/someurl/to/your/special/ajax/handler/for/text/fields',
 // ...
});
```
4. General configuration level - configuration stored on config object under main level without prefix - below example will set default URL for AJAX handler for all fields:
```javascript
$('.veditable').veditable({
 // ...
 AjaxUrl: '/someurl/to/your/default/ajax/handler',
 // ...
});
```
Default configuration stored in VEditable itself or plugin configuration - these are default values which will be taken if all above settings are not set.
Not all configuration options are available on any level. The configuration options their availability and way of using is described further in this section.