#Use

All PHP module classes need to inherit from Module.php.  Module.php provides a common interface that mod_access.php and other scripts can use to modify, update, and delete modules.

Some methods are not pure abstract and shouldn't be modified.  The `processIncomingModule()' and `processOutgoingModule()` methods can be overridden to allow for the processing of incoming and outgoing module data.  For example, you may want to normalize the z-index of sticky notes in the StickyNote module.