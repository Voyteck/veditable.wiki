* _HTML Tag:_ **veditable-ajax-url**
* _Field config setting:_ **AjaxUrl**
* _Fieldtype config setting:_ **[fieldtype]AjaxUrl**
* _General config level:_ **AjaxUrl**
* _Default value:_ _**none**_

Sets the URL to which field changes will be sent once field is modified and OK button is clicked. This setting is mandatory unless AJAX options are not set correctly (especially the ajax.url option - see below). If both AJAX settings and this option is set - this option overwites AJAX settings.

### Example
```html
<input type=text id='firstName' class='veditable' veditable-ajax-url='/url/to/firstname/ajax/handler'>
<input type=text id='lastName' class='veditable'>
<input type=text id='postalCode' class='veditable'>
<input type=checkbox id='checkName' class='veditable'>
```
```javascript
$(document).ready(function() {
  $('.veditable').veditable({
    fields: {
      lastName: '/url/to/lastname/ajax/handler',
    },
    textAjaxUrl: '/url/to/texttype/ajax/handler',
    AjaxUrl: '/url/to/default/ajax/handler'
  });
}
```
The above example will set following URLs for different fields:

* firstName field changes will be sent to /url/to/firstname/ajax/handler - as set on the tag directly
* lastName field changes will be sent to /url/to/lastname/ajax/handler - as set on field level setting
* postalCode field changes will be sent to /url/to/texttype/ajax/handler - as set on field type (text) level setting (all other text fields will be sent there)
* checkName field changes will be sent to /url/to/default/ajax/handler - as set as default URL for AJAX (since the field is not of text type)