= Virtual Machine Limitations

Oort rewrites the compiled WebAssembly code to insert a "gas" check after each basic block. This limits the number of WASM instructions executed per ship, per tick to 1 million. Ships that exceed this will explode.

Memory: TODO