The `clap-wrapper` project provides tools to run a CLAP plugin as other plugin formats in non-CLAP hosts
and as standalone executables. Using multiple strategies and projecting into multiple formats, the project provides
the C++ and CMake tools needed to re-deploy your CLAP, and allows a form of [clap-first](Wrapping-your-CLAP-%E2%80%90-A-Developer-Guide#clap-first-development) development.


**[Core Developer Documentation](Wrapping-your-CLAP-%E2%80%90-A-Developer-Guide)** explains how to use the wrapper system and
the variety of deployment options we provide. Start here.

Additional Documentation:

- [ChangeLog](ChangeLog) shows the changes between tagged releases.
- [Roadmap](The-Clap-Wrapper-Project-Roadmap)
- [DAW Compatibilty Matrix](DAW-Compatibilty-Matrix) gives an overview which DAWs are compatible with the plugin formats `clap-wrapper` supports.
- [CLAP features wrappers cannot support](Wrapper-Missing-Features) lists things where the wrapper format has a different or
smaller feature footprint than CLAP