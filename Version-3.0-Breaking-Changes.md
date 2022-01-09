This page is an easy way to track and share the expected breaking changes as part of version 3.0.

These are mostly driven by moving the g-cli tool to Rust for cross platform compatibility.

Mostly, there are just about modernising the minimum requirements and I don't expect a large knock-on affect.

1. 64 Bit OS Only - The tool will still work with 32 bit LabVIEW but the underlying operating system will have to be 64 bit.
2. Minimum LabVIEW version of 2015 (from 2011). This represents a similar age from the original release and I expect covers most users. It allows the use of VI Tester reporting in the CI toolchain which is currently limited to 2013.

Other than these I believe the main interface will remain the same.