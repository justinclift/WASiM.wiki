Welcome to the WASiM wiki!

Reference info for new developers:

### DWARF

* http://dwarfstd.org/doc/Debugging%20using%20DWARF-2012.pdf
* https://eli.thegreenplace.net/2011/02/07/how-debuggers-work-part-3-debugging-information
* https://yurydelendik.github.io/webassembly-dwarf ([source](https://github.com/yurydelendik/webassembly-dwarf))
* http://llvm.org/docs/CommandGuide/llvm-dwarfdump.html - Command line util for reading dwarf info
  * Works with the wasm files created by TinyGo. :smile:
* https://blog.tartanllama.xyz/writing-a-linux-debugger-elf-dwarf/

### Go

* https://godoc.org/debug/dwarf
* https://github.com/go-delve/delve/tree/master/pkg/dwarf/op ([docs](https://godoc.org/github.com/go-delve/delve/pkg/dwarf/op)) - Partial interpreter for DWARF

### Debuggers

* https://groups.google.com/d/msg/delve-dev/ZKVRn9NKwX8/Wj3Ha-mGAwAJ
* [GopherCon UK 2018: Liz Rice - Debuggers From Scratch](https://www.youtube.com/watch?v=ZrpkrMKYvqQ)

### Interesting future reading

* https://medium.com/free-code-camp/how-i-investigated-memory-leaks-in-go-using-pprof-on-a-large-codebase-4bec4325e192
* https://www.fastly.com/blog/hijacking-control-flow-webassembly