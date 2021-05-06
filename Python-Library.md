The YAML Path project makes a reference implementation of its standard available as a Python library (module).  This library may be used by other projects to easily integrate YAML Path capabilities.  While there are several supporting library files like enumerations, types, and exceptions, the most interesting library files include:

* [[yamlpath.py]]:  Encapsulate a YAML Path and its parsing logic.
* [[processor.py]]:  Processes YAMLPath instances to read or write data to YAML/Compatible sources.
* [[eyamlprocessor.py]]:  Extends the Processor class to support EYAML data encryption and decryption.
* [[merger.py]]:  Merges multiple documents together.
