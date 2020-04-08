Diwen.Xbrl is a .NET class library for low-level stand-alone handling of XBRL instances. It is focused on the serialization and deserialization of an object graph. Stand-alone means two things here:
*   It has references only to the framework class libraries
*   It does not load or resolve any urls or documents outside of the one being handled read or written (ie. has no knowledge of taxonomies or validations etc)

A normal use case for creating a XBRL instace would be roughly to:
1. Create a new Instance object
2. Add taxonomy related information such as entrypoint, namespaces for dimensions and domains, units, etc
3. Add Contexts and fill with explicit and typed members
4. Add Facts that reference the contexts and units
5. Output the Instance to file

This of course means that the software that is creating the Instance already has to have all the necessary information in the correct form with regards to the taxonomy used, or some way of translating or mapping it. 
For example the library has no concept of table based model, so any axis coordinates need to be converted to dimensional members.