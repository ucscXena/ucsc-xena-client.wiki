# UCSC Xena Coding Guidelines

## Xena Client (i.e. Xena Browser)

Code Repo

https://github.com/ucscXena/ucsc-xena-client

Javascript guidelines
 * Review architecture, debugging, and howto docs
 * Match the local code style in the file you are working on

   In general, this will be

   * 4-space, hard tabs
   * camel-case identifiers
   * tuck closing braces (lisp style), except for code blocks

    The linter will enforce other rules on commit.
    Exceptions should be made when it improves comprehension, e.g.
    if a 3rd party library exports snake-case identifiers, use
    them as-is.

    Additionally, generated or imported files may have different
    code styles.

 * Avoid use of mutable coding patterns (assignment, apart from variable
initialization). If a mutable pattern is unavoidable, e.g. for performance
reasons (as verified by a profiler), try to write a generic function that
encapsulates the computation. The mutation must not be observable outside the
scope of the function. underscore_ext.js is a good place to implement these
functions.

 * Avoid creating new classes. Use functions, immutable data structures
(via ehmutable.js), and ad hoc polymorphism (via multi.js).

 * Prefer underscore and es6 collection methods to writing explicit loops.

 * If you must write low-level, optimized code, don't make any changes without
first running some performance profiles, e.g. with the chrome debugger.

eslint will be run automatically on all commits. You will need
to fix any linting errors before a commit will succeed.


Doc links:

 * [Architecture overview](docs/overview.md)
 * [State updates, in detail](docs/immutable-updates.md)
 * [Debug strategies, widget hierarchy, etc.](docs/details.md)
 * [Writing an action handler](docs/howdoi.md)


## Xena Server (i.e. Xena Hub)
Code Repo

https://github.com/ucscXena/ucsc-xena-server

clojure guidelines

 * Lisp formatting is largely a solved problem. Use an appropriate editor plugin, such as vim-clojure-static.
 * Avoid use of JNI.

Doc links:
 * [Introduction to UCSC Xena Server](https://github.com/ucscXena/ucsc-xena-server/blob/master/doc/intro.rst)
 * [UCSC Xena Server Design](https://github.com/ucscXena/ucsc-xena-server/blob/master/doc/design.rst)
 * [Xena Database Schema](https://github.com/ucscXena/ucsc-xena-server/blob/master/doc/schema.rst)
 * [Web API](https://github.com/ucscXena/ucsc-xena-server/blob/master/doc/web_api.rst)
 * [Xena Web Console](https://github.com/ucscXena/ucsc-xena-server/blob/master/doc/web_console.rst)
 * [Command Line Tool](https://github.com/ucscXena/ucsc-xena-server/blob/master/doc/command_line.rst)

