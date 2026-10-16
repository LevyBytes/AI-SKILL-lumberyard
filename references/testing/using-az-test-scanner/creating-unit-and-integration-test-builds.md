# Using AZ Test Scanner: Using AZ Test Scanner, Creating Unit and Integration Test Builds

<a id="source-using-az-test-scanner"></a> <a id="source-using-az-test-scanner-1"></a> <a id="source-creating-unit-and-integration-test-builds"></a>

For executing the unit tests compiled into Lumberyard's libraries and executables, you can rely on the AZ test scanner. Because it discovers the libraries and executables on its own, the tool takes much of the manual effort out of testing. Developers also gain the freedom to concentrate only on whichever portions of Lumberyard matter to them.

Two pieces make up the AZ test scanner:
+ An AZ test runner executable that loads libraries to test and capture the test results
+ An AZ test Python module that performs the scanning and reporting functions

### Creating Unit and Integration Test Builds

By default, Lumberyard skips unit and integration tests during a build because including them grows the footprint of a game project. There is also the chance that test code disturbs performance in ways you do not expect. Whenever you want a component compiled together with its tests, a dedicated test variant exists that pairs with every configuration.

Producing a test build relies on the [Waf build system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-intro.md) exactly as a standard build does. What changes is simply appending `test` onto the platform. On Windows, any of the following commands will produce a test build:

```
// Build with tests using debug configuration. Outputs to the \Bin64vc141.Debug.Test folder.
lmbr_waf.bat build_win_x64_vs2017_debug_test -p all

// Build with tests using profile configuration. Outputs to the \Bin64vc141.Test folder.
lmbr_waf.bat build_win_x64_vs2017_profile_test -p all

// Build with tests using debug configuration. Outputs to the \Bin64vc142.Debug.Test folder.
lmbr_waf.bat build_win_x64_vs2019_debug_test -p all

// Build with tests using profile configuration. Outputs to the \Bin64vc142.Test folder.
lmbr_waf.bat build_win_x64_vs2019_profile_test -p all
```

**Note**
Testing is limited to the Windows debug and profile builds. No other platform qualifies, and release builds are likewise excluded.

To learn how tests are authored, refer to [Writing Tests for AzTest](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/testing-aztest-writing-tests.md).
