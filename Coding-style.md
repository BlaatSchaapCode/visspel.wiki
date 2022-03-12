# Coding style
* `#pragma once` over include guards
* hpp is c++, h is c
* c++20, no modules, coroutines, no complex ranges (for now).
* Use `enum class` instead of `enum`
* Use `nullptr` instad of NULL/0.
* Always initialize variables.
* Use `uint32_t` instead of `int` as the size is platform independent.
* No commented out code.
* Use the same namespaces as directories.
  * You may have namespace shorthands in the cpp files. (e.g. `namespace w = gui::widgets;` ). Prefer to use this over `using namespace ...;`
  * Prefer static functions over anonymous namespaces.
* For now, data can be in the code.
* Use const liberally. (e.g. `const int*`).
* All reference function arguments must be const.
* Use the existing stl.
* Be careful when writing templates. Don't overuse them. If you use them, consider using a concept.
* prefer typedefs such as `typedef uint8_t shipID;` instead of using the raw integers everywhere.
* Don't be afraid of making member variables public. This doesn't mean that all member variables should be public, but that it is often okay. Think of what people can do wrong and how much protection is provided if you make said variables private.
Note that the coding style are guidelines. If you have a good reason, you can deviate from it.

## A few notes on the stl
Some people may not be aware of the stl. Here a few things to prefer:
* filesystem access happens through the `std::filesystem` library.
* There are many datastructures. The proper default datastructures are `std::vector<T>` for most data. If you need key-value data, consider `std::unordered_list<>`. Don't write custom data structures unless you have a very good reason.
* Prefer `std::ranges` algorithms over the basic algorithms as it is less prone to errors. We don't yet use custom range views in this codebase but ranges
* Prefer `std::span` over pointer and size.
* Use `std::u8string_view` instead of `const std::u8string&` parameters.

## Naming conventions
* class: `MyClass`
* member variable: `m_variable`
* local variable: `variable`
* constants: `MY_CONST`
* pointers: `p_stuff` or `mp_stuff`
* globals/static: Don't! If you have to use them use `g_` or `s_` prefix, but if at all possible, don't.
Some names are so common that they often have specific meaning:
* it: iterator,
* i,j,k: loop indices.
* x,y,z: Absolute positions, may be loop indices.
* dx,dy,dz: Relative positions

# Design

## Design style
* Procedural, OOP, etc, can work well together.
* No inheritance unless necessary. 
* UTF-8 using std::u8string and std::u8string_view.
* Filesystem uses std::filesystem::path if possible

# UX
* Game is in British and Dutch using some future determined localisation (gnu gettext ???). Log files are British only.
* The game will be 2.5d.

# Compilation requirements
* Code should compile in the most modern stable gcc and clang.
* Use -werror and -wall
* Code should be formatted with clang-format