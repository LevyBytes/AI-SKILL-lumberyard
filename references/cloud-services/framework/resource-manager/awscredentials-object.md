# AWSCredentials Object: AWSCredentials Object

<a id="source-awscredentials-object"></a>

AWS credential data read from the `.aws/credentials` file is held by the `AWSCredentials` object. At heart it wraps a Python `ConfigParser` object. The `AWSCredentials` object copes with the AWS credential file's reliance on the `default` section, which clashes with the way `ConfigParser` treats defaults.

To get hold of an `AWSCredentials` object instance, call the `load_credentials` function on an `AWSContext` object.

****

| Name | Description |
| --- | --- |
| add_section(section_name) | Adds a section. |
| get(section_name, option_name) | Reads the value of an option within a section. |
| has_option(section_name, option_name) | Reports whether an option is present in a section. |
| has_section(section_name) | Reports whether a section is present. |
| items(section_name) | Hands back a list of the name-value pairs for a section's options. |
| options(section_name) | Hands back a list of the options in a section. |
| read(path) | Loads credentials out of the file at the path you give. |
| remove_option(section_name, option_name) | Takes an option out of a section. |
| remove_section(section_name) | Takes a section out. |
| sections() | Hands back a list of section names. Each profile shows up as one section. |
| set(section_name, option_name, value) | Assigns a value to an option. |
| write(path) | Writes credentials out to the file at the path you give. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.
