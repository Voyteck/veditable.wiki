Plugin uses various INPUT tags (or other - depending on which plugin is used) to create inline editing controls. As default plugin will create the appropriate panel that will include the value of the field together with edit button, as well as will encapsulate the field editing control within another panel and add the OK/Cancel buttons. Plugin also implements sending the values using AJAX transations directly to backend for processing.

In general plugin does not use FORM for sending, while implementing single AJAX calls per every field change.
Plugin contains various configuration options that includes way how the buttons or fields itself should look like (by adding various classes or manipulating HTML tags used for their creation) as well as allows to setup various callback functions for different actions. It also implements several events that can be programmed according to the needs.

Controls that can be used with plugin are setup as plugins - currectly **text**, **checkbox** and custom **checkgroup** controls are implemented. New will be added in time.
