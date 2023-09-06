# Virtual Machine Limitations

Oort rewrites the compiled WebAssembly code to insert a "gas" check after each basic block. This limits the number of WASM instructions executed per ship, per tick to 1 million. Ships that exceed this will explode.

Memory: TODO (code, stack, heap)

All ships in a team run in the same WebAssembly VM. This is due to browser limitations on some platforms on the number of VMs that can be created. In order to prevent communication between ships outside of the radio system certain Rust language features like `static` and `unsafe` are disallowed by the compiler.

Due to implementation differences between the various browsers and native WASM VMs (mainly floating point optimizations) a simulation with the same code/scenario/seed can very rarely produce different results on different platforms. When this happens, the native VM (as used by the tournament code) is canonical.