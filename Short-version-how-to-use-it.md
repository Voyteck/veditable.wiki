To use various plugin functions you first need to load them - e.g.:
```html
<script type="text/javascript" src="/js/veditable/veditable.js"></script>
<script type="text/javascript" src="/js/veditable/plugins/text-plugin.js"></script>
<script type="text/javascript" src="/js/veditable/plugins/checkbox-plugin.js"></script>
<script type="text/javascript" src="/js/veditable/plugins/checkgroup-plugin.js"></script>
```
You can load them both before and after the main file - both ways it should work.

Then you can simply create appropriate input and make it selectable - e.g. using specific class (I use .veditable, but you can use whichever you want):```html<input type=text id=email class='veditable' />```

Then you need to initiate VEditable once your document is ready:
```javascript
  $(document).ready(function() {
    $('.veditable').veditable({
      AjaxUrl:      '/someurl/to/your/default/ajax/handler'
    });
  }
```
**At the moment only text, checkbox and checkgroup (custom control) are implemented**. Since any control is handled using the plugin - you can create plugins by yourself or simply wait until I will need one and get it then :) Of course if you develop a plugin for any control - you are more than welcome to share it with others :)