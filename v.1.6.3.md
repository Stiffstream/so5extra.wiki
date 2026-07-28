This page describes changes and new features of v.1.6.3.

Building via MxxRu is no longer supported. The only build tool is CMake. The dependencies are downloaded by CMake's FetchContent.

There is a new CMake option `SO5EXTRA_SANITIZE` that accepts values `OFF` (the default), `thread` and `address`. If `SO5EXTRA_SANITIZE` is not `OFF` then the project will be built with the corresponding sanitizer. Please note that sanitizers are supported for GCC and clang only.

The `#pragma once` is no longer used in so5extra's header files. Those pragmas have been replaced by old traditional way with `#if !defined` and `#define` instruction to avoid potential problems with `#pragma once` (which isn't standard unfortunately).
