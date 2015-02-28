These are our ideas of projects for Google Summer of Code 2015

Ideas coming from students are always welcome. Feel free to join us in #balde @ Freenode and suggest something new!


## Template engine: implement iterable types

* **Difficulty:** hard
* **Required skills:** C, data structures, memory allocation

The current implementation of the template engine supports basic conditional logic (``if``/``else``/``endif`` blocks), includes and some other cool features, but loops aren't trivial to implement because the user needs a clean and easy way to declare iterables, allowing usage of custom types, with automatic allocation/cleanup of memory, etc.

This idea requires the implementation of a generic data type, similar to GLib's GValue, but easier to declare/use in templates.


## Quickstart program

* **Difficulty:** easy
* **Required skills:** C or Python, autotools, M4

Setting up a simple balde application isn't a simple task. The user needs to create the build system, adding rules to build the templates, create required directories, create the testing infrastructure, etc.

This idea consists on creating an interactive software to generate a balde project after asking questions to the user, including autotools based build system, test infrastructure, documentation infrastructure, etc.


## Custom error handlers

* **Difficulty:** medium
* **Required skills:** C

The current implementation returns HTTP errors as simple text/plain content, and isn't customizable. Users should be able to define custom views, to be used by the framework when a given HTTP error happens.


## Application, Request and Response hooks

* **Difficulty:** medium
* **Required skills:** C

The current implementation just allows users to define custom code to run before each request received by the balde application. Users should be able to define custom code to run in all the phases of the application lifecycle: before and after application starting, before and after the handling of the request from the client and before and after sending the response to the client.


## Windows support

* **Difficulty:** medium
* **Required skills:** C, autotools, Windows

The usage of GLib makes it possible to run balde in Windows, but some stuff does not works out of the box. Some dependencies must be fixed to build in Windows, and we need scripts to create a Windows build infrastructure and an automatic installer, to be able to ship Windows installers for all our releases.