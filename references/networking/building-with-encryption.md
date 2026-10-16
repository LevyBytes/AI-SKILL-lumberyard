# Building with Encryption: Building with Encryption, Building Your Project with Encryption, Building Without Encryption

<a id="source-building-with-encryption"></a> <a id="source-building-with-encryption-1"></a> <a id="source-building-your-project-with-encryption"></a> <a id="source-building-without-encryption"></a>

Pulling the GridMate library into your project brings encryption support along automatically. That said, since the GridMate library links statically, you first have to tweak the [WAF build script](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-using-module.md) (wscript) that uses GridMate.

### Building Your Project with Encryption

Putting encryption to work with GridMate means editing your `.wscript` file to add a GridMate dependency, link the OpenSSL library, and point at the OpenSSL library paths.

**To modify your .wscript file to use OpenSSL with GridMate**

1. Add the line below to create a dependency on GridMate:

```
   use = ['GridMate']
```

1.  Add the line below to link the OpenSSL library:

```
   win_lib = ['ssleay32', 'libeay32']
```

1. Add the OpenSSL library paths, as shown below. Inside the Lumberyard install directory, these paths sit in the `dev\Code\SDKs\OpenSSL\lib\` folder:

```
   win_x64_debug_libpath = [ bld.Path('Code/SDKs/OpenSSL/lib/vc120_x64_debug') ],
   win_x64_profile_libpath = [ bld.Path('Code/SDKs/OpenSSL/lib/vc120_x64_release') ],
   win_x64_release_libpath = [ bld.Path('Code/SDKs/OpenSSL/lib/vc120_x64_release') ],
   win_x64_debug_dedicated_libpath = [ bld.Path('Code/SDKs/OpenSSL/lib/vc120_x64_debug') ],
   win_x64_profile_dedicated_libpath = [ bld.Path('Code/SDKs/OpenSSL/lib/vc120_x64_release') ],
   win_x64_release_dedicated_libpath = [ bld.Path('Code/SDKs/OpenSSL/lib/vc120_x64_release') ]
```

### Building Without Encryption

When your project uses GridMate but has no need for encryption support, make sure the `GridMateForTools` line appears in your `.wscript` file:

```
use = ['GridMateForTools']
```
