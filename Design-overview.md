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