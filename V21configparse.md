= Configuration Parsing Rework =
The configuration file is processed by a combination of a Bison/Flex parser and specialized C code.  This has the following deficiencies:

* The parser is pretty simple.  The lexer does minimal tokenizing, the parser is very simple and the parse tree is a generic linked list of token names and string values.  This requires extra string scanning and tokenizing code throughout the code base.

* There are some minimal parse tree walking functions but they are very generic and limited.

* The real work of processing the parse tree is scattered across the code base.  Much of this code is replicated with minor pattern changes.

* Since most of the processing is dispersed, it is not consistant, especially in error reporting and handling and in places cumbersome.

This task unifies all the processing into common functions that are driven by simple static tables.  This consolidates the code and standardizes error handling and reporting.

== Status ==
Code is in progress and a current review branch is [http:/github.com/lieb/nfs-ganesha/tree/config_review config_review branch].

