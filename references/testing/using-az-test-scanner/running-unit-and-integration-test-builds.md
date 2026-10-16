# Using AZ Test Scanner: Running Unit and Integration Test Builds

<a id="source-running-unit-and-integration-test-builds"></a>

Once a test build finishes, you will find `AzTestRunner.exe` sitting in the `\Bin64vc141.Test` folder. Running tests directly through it is possible, but the better practice is to drive `AzTestRunner.exe` automatically through the test scanner.

There are two routes for invoking the scanner:
+ Include the AZ test module in your Python path: `python -m aztest`.
+ Use the `lmbr_test.cmd` script located in the Lumberyard `\dev` folder. This automatically includes the AZ test module in your Python path and sends all script parameters to the module.

In the next example the `lmbr_test.cmd` script is used. Although the scanner exposes many options, the single mandatory argument is which build directory to scan. The command below scans the whole test build:

```
// Scan entire test build and run all found tests
lmbr_test.cmd scan --dir Bin64vc141.Debug.Test
```

**Note**
A scan by default touches only libraries and leaves discovered executables alone. The reason is that an executable not configured to run tests will block the scanner until you manually close the application.

Three kinds of output files come out of the scanner, all of them written into whatever working directory the scanner was launched from:
+ The `aztest.log` file that contains a log of all test output
+ Several `.xml` files that contain the test results of each library and executable that has tests, time stamped by default
+ An `.html` file that contains a summary of the test results from the entire scan, time stamped by default

Below is the complete set of options:

By default the scanner executes unit tests only, since those run quickly and have no dependency on engine resources. When you instead want integration tests, pass the `--integ` flag to the scanner:

```
// Scan test build and run integration tests on CrySystem.dll
lmbr_test.cmd scan --dir Bin64vc141.Debug.Test --only CrySystem.dll --integ
```

**Note**
You will get the best outcome by running integration tests against one library at a time or against an allow list. A full-build scan can run for hours before it finishes.

****

| Option | Required? | Description |
| --- | --- | --- |
| --dir, -d | Yes | The directory to scan for tests. |
| --runner-path | No | Path to the AZ test runner executable (the default is to look in the directory specified by --dir). |
| --add-path | No | Adds path to system path before running tests; used for resolving library or executable dependencies. |
| --output-path | No | Sets the path for output folder prefix (the default is \dev\TestResults ). |
| --integ, -i | No | If set, runs integration tests instead of unit tests. |
| --no-timestamp | No | If set, removes the time stamp from output files. |
| --wait-for-debugger | No | If set, tells the AZ test runner executable to wait for a debugger to be attached before running tests. |
| --bootstrap-config | No | Path to a JSON configuration file for bootstrapping applications required by libraries. |
| --limit, -n | No | Sets a limit for the maximum number of modules to scan. |
| --only, -o | No | Sets a filter to run tests on only the specified library or executable name. |
| --whitelist-file | No | Path to a new line-delimited file used as an inclusion list. The new line-delimited file allows for regular expressions when matching. |
| --blacklist-file | No | Path to a new line-delimited file used as an exclusion list. The exclusion list takes precedence over the inclusion list. The new line-delimited file allows for regular expressions when matching. |
| --exe | No | If set, causes the scanner to call executables for testing. (The default is to test only libraries.) |

You can also hand the scanner extra parameters that it forwards on to the testing framework itself. C++ unit testing in Lumberyard relies on GoogleTest and GoogleMock. Such parameters go directly on the scanner command line, as shown here:

```
// Scan CrySystem.dll and shuffle the test order before running
lmbr_test.cmd scan --dir Bin64vc141.Test --only CrySystem.dll --gtest_shuffle
```

Waf can chain the scanner in as well, letting a single command line both build the tests and execute them. The `run_tests` Waf command points the scanner at the folder from your most recent build. As an example:

```
// Build a debug test build and then run tests in it
lmbr_waf.bat build_win_x64_vs2017_debug_test -p all run_tests
```

When you use `run_tests`, it targets the `\Bin64vc141.Debug.Test` folder for scanning on its own and applies the `all` inclusion option. Although `run_tests` is not required by the build step, it consistently lines up with the last build performed. Every scanner parameter can also be forwarded through with `--test-params`:

```
// Run tests on the last build with additional parameters (use quotes to capture as string)
lmbr_waf.bat run_tests --test-params="--no-timestamp"
```

When you want to build and test just a single module, the `--target` flag does that:

```
lmbr_waf.bat build_win_x64_vs2017_debug_test -p all --target CrySystem run_tests
```


Prerequisites: [owning section or bus context](creating-unit-and-integration-test-builds.md).
