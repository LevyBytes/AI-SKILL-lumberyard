# Writing Tests for AzTest: Configuring Your Module for Testing

<a id="source-configuring-your-module-for-testing"></a>

For a module or gem that already ships with Lumberyard, this configuration is already in place, so you can move past this step. The configuration is only required when you are bringing tests to modules, projects, or tools that are not part of Lumberyard.

Every module and library in Lumberyard has to be set up for Waf. Should configuring build modules in Waf be new to you, read [Adding a Build Module](../../build-tools/waf/adding-a-build-module/creating-a-new-module.md) first.

**To configure your module for Waf**

1. Create a `.waf_files` content file that lists the files for the test. A separate `.waf_files` content file for test files keeps the test files from being compiled in normal builds. Your file name should make it clear that it contains only test files. Existing Lumberyard modules and gems use the naming convention `<module_name>_test.waf_files`.

A `.waf_files` file for a HelloWorld module is shown in the example below.

```
   {
   "none":
       {
           "Tests":
           [
               "HelloWorldTestMain.cpp"
           ]
       }
   }
```

Once the file exists, you have to point your module's `wscript` at it. Declaring that the file belongs solely to test builds means adding `test_all_file_list` into the `wscript` configuration, as the following example does.

```
   # HelloWorld wscript
   def build(bld):
   
       bld.CryEngineModule(
           target    = 'HelloWorld',
           vs_filter = 'Engine',
           file_list = 'helloworld.waf_files',
           use       = ['AzCore'],
   
           # Testing
           test_all_file_list = 'helloworld_test.waf_files'
```

1. Create a test hook for AZ Test Scanner. How you create a test hook depends on whether you want to build a dynamic library or an executable file. Static libraries are not currently supported for testing.
   +

**To create a test hook for a dynamic library**
Since a dynamic library does not expose its built-in tests, you have to publish a dedicated test function for the AZ test scanner. Publishing that function is done through a convenience macro AzTest supplies, placed in a test-only `*_test.waf_files` file, as shown next.

```
     // HelloWorldTestMain.cpp
     
     #include <AzTest/AzTest.h>
     
     AZ_UNIT_TEST_HOOK();  // Runs unit tests
     AZ_INTEG_TEST_HOOK(); // Runs integration tests
```


To understand how unit tests differ from integration tests, refer to [Creating Unit Tests and Integration Tests](creating-unit-tests-and-integration-tests.md).
   +

**To create a test hook for an executable file**
Building an executable calls for publishing a test function and reworking the executable's main function so it runs tests rather than its usual program logic. That test function signals to the AZ test scanner that tests are present in the executable and that proceeding is safe.

Here is how to adjust your main function:


Prerequisites: [owning command, object or section context](overview.md).
