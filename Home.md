## Notes for mac os
The project fails to build due to the 'woba-rs' library. In the 'build.rs' file, please ensure that the line println!("cargo:rustc-flags=-l dylib=stdc++") is commented out. It's essential to note that 'stdc++' is unavailable on macOS.

Additionally, within 'woba.cpp', the error message "no member named '__cxa_exception_type' in 'std::exception_ptr'" will hinder the compilation of the library. This issue must be addressed by replacing the problematic code with an alternative solution.