# Creating Third\-Party Library Configuration Files for Waf

<a id="source-creating-third-party-library-configuration-files-for-waf-using-uber-files"></a> <a id="source-overview"></a> <a id="source-creating-third-party-library-configuration-files-for-waf"></a> <a id="source-creating-third-party-library-configuration-files-for-waf-1"></a> <a id="source-key-features"></a> <a id="source-centralized-management"></a>

Bringing third-party libraries into the build is something Lumberyard's Waf build system can do. Waf's `uselib` mechanism handles injecting a third-party library's dependency into any project or module correctly. Within the `wscript` file, the `uselib` attribute names all-caps identifiers standing for the third-party libraries. Those identifiers are defined in `.json` configuration files that may live either in the global `_WAF_\3rdParty` directory or in the gem-specific `3rdParty` directory. Each configuration file carries the library's details, such as include paths, library paths, and linkage information, and additionally records the library's kind: header-only, static, or shared/dynamic.

**Topics**
+ [Key Features](key-features.md)
+ [Supported Library Types](dynamic-library-configuration.md)
+ [Using Aliases](shared-libraries.md)
+ [Creating Entries for Multiple Related Libraries](aliasing-library-lists.md)
+ [Third-Party Library Configuration File Attributes](third-party-library-configuration-file-attributes.md)
+ [Special Reserved Words](third-party-library-configuration-file-attributes.md)

### Key Features

Among the strengths of the `uselib` mechanism are centralized management plus an abstraction layer that makes reusing the same libraries across Lumberyard projects and modules straightforward.

### Centralized Management

Keeping the build details inside one file centralizes how third-party libraries are managed. That single-file approach also pays off when something changes, such as a different include path or library for the third-party library. These configuration files may be global to the whole engine or gem-specific, depending on which gems are enabled for the game.
