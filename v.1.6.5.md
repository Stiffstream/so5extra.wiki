This page describes changes and new features of v.1.6.3.

This version is updated for SObjectizer-5.8.7.

**ATTENTION.** Since v.1.6.5 so5extra requires C++20 as the minimal C++ standard (it is because so5extra-1.6.5 is based on SObjectizer-5.8.7).

The `sync` submodule now contains async versions of main methods and functions: `ask_value_async`, `ask_opt_value_async`, `request_reply_async` and `request_opt_reply_async`. Those methods/functions are based on C++20 coroutines.
