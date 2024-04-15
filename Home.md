## Hypercard
During the 1980s and 90s, Apple's HyperCard revolutionized computer interaction. Created by Bill Atkinson, it offered a user-friendly environment for multimedia projects. HyperCard's hypertext system allowed users to create linked "stacks" of digital cards easily. Its drag-and-drop interface made it accessible to non-programmers. Widely popular on Macintosh computers, it found use in education, business, and creativity. Claris, an Apple subsidiary, supported its growth with a development kit, fostering a vibrant ecosystem of add-ons. Though discontinued in 2004, HyperCard's legacy as a symbol of creative computing endures, showcasing the power of intuitive software experiences.

### File format resources
[HyperCard Stack File Format (from Sustainability of Digital Formats: Planning for Library of Congress Collections)](https://www.loc.gov/preservation/digital/formats/fdd/fdd000537.shtml)

## Notes for mac os
The project fails to build due to the 'woba-rs' library. In the 'build.rs' file, please ensure that the line println!("cargo:rustc-flags=-l dylib=stdc++") is commented out. It's essential to note that 'stdc++' is unavailable on macOS.

Additionally, within 'woba.cpp', the error message "no member named '__cxa_exception_type' in 'std::exception_ptr'" will hinder the compilation of the library. This issue must be addressed by replacing the problematic code with an alternative solution.

[Hypertalk](Hypertalk)

[XFCN & XCMD](XFCN-(external-functions)-&-XCMD-(external-commands))