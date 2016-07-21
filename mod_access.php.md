mod_access.php is the AJAX-able script that should be used for the dynamic loading of modules. 

mod_access.php looks for several POST parameters:

action - the action requested (get, update, delete)
class - the class of module so appropriate handlers can be called
module - the guid of the module

As with all HTTP Post requests, it is a good idea to set a callback function.

An example is given below.

#Getting a module from the database
Modules are often retrieved from a database.  
```javascript
var me = this;
$.post("/mod_access.php", {
        action:"get",
        class:'StickyNote',
        module:me.mod_id
    }, function(data){   //get module, parse new notes, refresh on-screen content
        me.noteCache = JSON.parse(JSON.parse(JSON.parse(data)[0].data)); //really shitty workaround for garbage data storage practices
        me.refresh();
    });