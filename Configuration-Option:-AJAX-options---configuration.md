* _HTML Tag:_ **_Not Available_**
* _Field config setting:_ **ajax**
* _Fieldtype config setting:_ **_Not Available_**
* _General config level:_ **ajax**
* _Default value:_ **_none _**

Stores object that can be used for [$.ajax()](http://api.jquery.com/jquery.ajax/) function call. **ajax.url and ajax.method values can be overwritten by [AjaxUrl](https://github.com/Voyteck0/veditable/wiki/Configuration-Option:-AJAX-URL) and [AjaxMethod](https://github.com/Voyteck0/veditable/wiki/Configuration-Option:-AJAX-Method) settings**. Additionally once $.ajax() is called - the ajax.data object is extended by FieldName and FieldValue data (see [AJAX transaction](https://github.com/Voyteck0/veditable/wiki/AJAX-transaction) section). These values are overwriting any values that might have been set on configuration level.
