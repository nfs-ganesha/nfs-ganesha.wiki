## Default Ganesha Backtraces

By default, when Ganeshsa crashes, it generates backtraces and output them into the log file. 
The default format of the backtrace is the following:

`#<line_number> <func_name> + 0x<func_offset> [ip=<hex_ip>] [sp=<hex_sp>]`

## Manually extracting more info from backtrace
#### Steps:
* define this function for your shell:

`addr2lines() ( perl -ne '$m = s/(.*).*\(([^)]*)\).*/gdb -nh -q -batch -ex "info line *\2" \1/;print $_ if $m' | bash )`

* Then issue this command:

`tac /var/log/ganesha {or whatever it's called} | grep -F -m1 -B 1000 'stack backtrace follows' | head -n -1 | tac | addr2lines | sed -e "s@Line \([0-9][0-9]*\) of .\(/[/a-zA-Z0-9_\.]*\). starts at address \(0x[0-9a-f]*\)..\([0-9a-zA-Z_]*\)+.*@\3 \4 \2:\1@" | sed -e "s@No line number information available for address \(.*\)@\1@" `

## Generating backtrace logs with more info
#### Steps:
* Build Ganesha using the cmake flags USE_UNWIND, USE_UNWIND_ENRICHED_BT.
* Make sure you have addr2line util installed on your target machine.

This will Generate the default backtrace log as well as 
another backtrace with the following format:

`#<line_number> at code path <code file>:<code line> from binary <binary path>`