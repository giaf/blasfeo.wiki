This guide will instruct the user how to compile BLASFEO on Windows using 3 compilers.  
It is assumed that BLASFEO is on the folder (Either download / pull the master or download the latest release) `<BLASFEOFolder>`.

## Compilation with (Microsoft Visual Studio) MSVC

This instructions will compile BLASFEO using MSVC compiler.  

1. Open Command Line Terminal (CMD).
2. Verify `CMAKE` is on the path (`echo %PATH%`).
3. Go to `<BLASFEOFolder>` and create a folder called `Build` and enter it.
4. Run `cmake -G"Visual Studio 15 2017 Win64" -DBUILD_SHARED_LIBS=OFF -DTARGET=GENERIC -DBLASFEO_TESTING=OFF -DBLASFEO_BENCHMARKS=OFF -DBLASFEO_EXAMPLES=OFF ..`. Wait for the build process to finish.
5. Run `cmake --build . --config Release`. Wait for the compilation to end. Once ended the `BLASFEO` librtary will be available at `<BLASFEOFolder>\Build\Release`.

The above will create a static library which is compiled against the Threaded Dynamic Library flavor of Microsoft Visual C Run Time Library (Known as `\MD` in MSVC).

In order to create Dynamic Library one should set `-DBUILD_SHARED_LIBS=ON`.
The above doesn't compile the Examples, Benchmarks and Testing as they require `libm` which isn't available in MSVC.