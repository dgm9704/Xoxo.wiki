Diwen.Xbrl is a .NET class library for low-level stand-alone handling of XBRL instances. It is focused on the serialization and deserialization of an object graph. Stand-alone means two things here:
1.  It has references only to the framework class libraries
2.  It does not load or resolve any urls or documents outside of the one being handled read or written (ie. has no knowledge of taxonomies or validations etc)

