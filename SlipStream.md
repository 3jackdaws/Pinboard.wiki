SlipStream is a JavaScript class that provides a way for the application server to "push" content to a client browser.  This means that a client need not constantly poll the server for new data.  Server push saves on data, processing time, and is a much cleaner way to get new module info from the application server.  

#Basics
After opening a connection with SlipStream, the server will "push" new data only when specific conditions are met.  This conditions must be set server-side.  Server side scripts should use the SlipStream PHP class to register return conditions (this is not fully implemented and tested yet).

##Registering a module with the SlipStream global object
Since there should only ever be one SlipStream object per page and there may be multiple modules per board, you must register a module with the SlipStream object.  The SlipStream.register method takes a json object as the first parameter and a callback function as the second parameter.  The json object consists of: the type of module and the module id in standard json format:
```javascript
    var module_id = module.getAttribute("guid")
    SlipStream.register({StickyNote:module_id}, function(data){
        var new_sticky_notes = JSON.parse(data);
        sticky_note_module.refresh();
    });
```

SlipStream will only hand the registered module its own data.  