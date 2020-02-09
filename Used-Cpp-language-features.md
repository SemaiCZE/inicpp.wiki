# Used C++ language features

Inicpp project is using a lot of new C++ features, mostly from C++11 and C++14 standards. Let's introduce some of them:

- **using directive**

  Modern way of `typedef` is use of `using` keyword. So `using vec = std::vector<int>;` and `typedef std::vector<int> vec` are equivalent.

- **smart pointers**

  Using smart pointers for memory management is a great practise to avoid memory leaks. We are using both `std::unique_ptr` and `std::shared_ptr`. Creating is performed by `std::make_unique` and `std::make_shared` functions, which should be better than assigning raw pointer to newly allocated memory into one of the smart pointers. `std::make_unique` is part of C++14, `std::make_shared` was also in C++11.

- **literals**

  From C++11 you can define your own literals (suffixes to types). Literal is defined as `operator "" suffix()` function. Suffix `s` to `const char *` value is used in inicpp, which returns `std::string` object. This suffix is in `std::literals` namespace from C++14. For example, if you have `auto str = "hello"s;`, `str` variable will be of type `std::string` (because `"hello"s` is of the `std::string` type).

- **type traits**

  For retrieving some information about type argument in templates could be used type traits. Comparing type argument againts other type is done by `std::is_same<T, U>` function (since C++11).

- **enum class**

  Enum classes are quite known features of C++11. It allows you write type safe enumerations. Small example: `enum class option_item: bool { single, list };` says, that `option_item` is enumeration with 2 values with underlying type `bool`. Values are used as `option_item::single`.

- **brace initializer list**

  Brace initializer list can be used to easily initialize some object, mostly `struct`. For example, we have `struct A {int a; int b; };`. Initialization of such object could be done as `A a = { 1, 5 };` of better `A a { 1, 5 };`. In inicpp context, section schema konstructor takes a structure with some data. In GCC (tested 5.3 and 6), following is allowed:

  ```{.cpp}
  section_schema sect_schema({ "section_name", item_requirement::mandatory, "comment" });
  ```

  But for some reason, this can't be done in MSVC++ compiler yet. More fun is with option schema, where required data structure is derived from some base structure. Simple brace initialization is not possible this way, but this will change with C++17 standard, where following will be possible:

  ```{.cpp}
  option_schema_params<string_ini_t> opt { {"opt", item_requirement::mandatory,
    option_item::single, "default value", "opt comment"}, nullptr};
  ```

- **move semantics**

  One of the greatest features of C++11 standard is move semantics. We try to use it when possible to allow compiler gain some more speedup to the library.