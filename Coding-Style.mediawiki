==Function and Structure Documentation==

Some notes on coding style: https://github.com/nfs-ganesha/nfs-ganesha/blob/next/src/doc/coding_style/doxygen.txt

==clang-format==

We have made a decision recently to use clang-format to enforce many aspects of coding style. Please make sure the commit hook is installed.

We expect code to be formatted by clang-format, while it allows some discretion, it should be used to auto-format your code. Some contributors elect to integrate clang-format with their editor.

==Checkpatch==

While we have converted to clang-format as our primary style enforcement, style enforcement was previously done with Checkpatch. We still expect code to pass Checkpatch with the current settings as much as possible, so the commit hook runs checkpatch.pl after clang-format.

Some notable things that clang-format will give a pass on that checkpatch will flag that we expect to be addressed:

* Blank line between declarations and code
* 80 column limit on code
* Please don't break up strings onto multiple lines - a string may exceed the 80 column limit
* Note that there are %"PRIx32 style macros for printf of uint32_t, int32_t, uint64_t, and int64_t that break up format strings, line breaks will then be expected to maintain the 80 column limit other than for an unbroken string.

Note that we follow many of the Linux Kernel style requirements, using checkpatch.pl to verify style. Patch submissions are generally expected to conform to the style. There are a few places we make exceptions. Continuous Integration will run checkpatch.pl on your submissions and they will be reported. Any exceptions will be noted during code review, otherwise we expect these errors and warnings to be cleaned up.

==Git Hooks==

Install git hook to run checkpatch.pl: https://github.com/nfs-ganesha/nfs-ganesha/blob/next/src/scripts/git_hooks/install_git_hooks.sh

The checkpatch.pl script: https://github.com/nfs-ganesha/nfs-ganesha/blob/next/src/scripts/checkpatch.pl 

==Additional Style Preferences==

We have some style preferences that are not enforced by the above tools.

* We have a strong preference to avoid CamelCase and instead_use_underscores. CamelCase is acceptable for code, especially C++ code, that is interfacing with a library that has CamelCase identifiers.
* There is some preference to call out struct foo rather than use foo_t from a typedef. Note that older code does make use of typedef. If you choose to use typedefs, please be consistent.
* Please avoid using C++ keywords like "export." If you are adding to an existing file that heavily uses "export" that is OK, but please ONLY use "export" for a gsh_export variable.
* When defining a structure, especially one that will be used outside a small localized bit of code, please consider a short prefix for each member of the structure to make it easier to search the code for use of the structure members.
* Please avoid common identifiers, especially for structure members (an advantage of using a prefix, is then "count" or "size' become more unique).