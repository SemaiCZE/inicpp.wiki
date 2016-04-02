# Design overview

## Rehearsal

For basic inspiration we were looking for libraries which can parse configuration files. We targeted mainly C++ ones, but some other (C, C#, Python) could be useful as well.

- **YAML-CPP** ([link](https://github.com/jbeder/yaml-cpp))

  This is probably the most friendly to use C++ configuration parser we've seen packed with all needed advanced features. We use it a lot and had no major issue with it so far. It's written in moder C++ with good integration with STL. Also, reasonably good documentation and support on StackOverflow make this library very popular. This project is our best inspiration.

- **jsoncpp** ([link](https://github.com/open-source-parsers/jsoncpp))

  Popular and lightweight C++ library for interacting with JSON formatted files. Advantage of this project is possibility to use it as single `.h` file, which is pretty nice. Newer versions have also C++11 support. Support of comments is present despite lack of standard, but on the other hand JSON schema validation is missing. Documentation is quite great.

- **inih** ([link](https://github.com/benhoyt/inih))

  Originally C library with simple C++ wrapper. It's simple and fits easily into embedded devices. But no schema validation is supported.

- **configparser** ([link](https://docs.python.org/3.5/library/configparser.html))

  Standard Python module for parsing INI-like configuration files. It's easy to use and configure. It has some nice features like link support (`${Section:Option}` or `%(option)s` syntax). But schema validation is not supported - probably it has no sense in Python. Documentation has also high standards.


## Decisions and specification

Following text specify more details about our decisions about API proposal.

- **classes**

  Splitting this problem into classes is quite straightforward. Main class wiht loaded configuration is `config`, which holds collection of `section` classes, each containing collection of `option` classes. `parser` has only static methods to read and write configuration. Schema for validation has similar separation. For sure there will be other classes, but not as a part of public API.

- **load/store formats**

  In addition to assignment, _inicpp_ can read configuration from file, input stream and string. Write can be performed to output stream of file. Schema (default configuration) cen be written to a file or output stream the same way as normal configuration.

- **links**

  Links are just text replacement. They are processed during loading of configuration. To avoid problems with cyclic dependencies, link can point only to location already known (eq. up in configuration file). _Inicpp_ will not preserve links when you load and store file with them. Also, links cannot be created at runtime (technicaly they can be created as basic string value, but no evaluation is performed). If someone has tuned config with links, he won't let any library to update it. Otherwise machine created configuration needs no links, computers don't care and human will barely read computer generated files.

- **comments**

  Inicpp will not read comments from input file and will not store them when configuration is saved. Reasons are similar to previous bullet. In our opinion, comment are important only for human created configurations.

- **types**

  Types are mapped to native C++ types as close as possible. For pleasant usage there are typedefs for each of the types as well as enumeration value for specifying the type to schema.

  | INI type | C++ native type | inicpp typedef | inicpp option_type |
| ---: | ---: | ---: | ---: |
| boolean | bool | boolean_t | option_type::boolean_e |
| signed | int64_t | signed_t | option_type::signed_e |
| unsigned | uint64_t | unsigned_t | option_type::unsigned_e |
| float | double | float_t | option_type::float_e |
| enum | std::vector\<std::string\> | enum_t | option_type::enum_e |
| string | std::string | string_t | option_type::string_e |

- **lists**