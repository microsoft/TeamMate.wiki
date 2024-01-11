Right now we are only shipping 32-bit TeamMate, so beware of platform mismatches if you are running x64 Windows.

To debug a dump:

1. Use a 32-bit WinDBG / CDB.
1. Use https://github.com/poizan42/soswow64 so you can use the 64-bit SOS from .NET framework.

For example, to look at memory usage:

1. !wow64exts.sw
1. .load soswow64
1. !dumpheap -stats
1. !dumpheap -type <main types>
1. !gcroot <address>
