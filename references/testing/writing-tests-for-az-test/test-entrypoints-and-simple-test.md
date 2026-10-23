# Writing Tests for AzTest: Configuring Your Module for Testing - // Main.cpp, Creating Tests, Creating a Simple Example Test

<a id="source-creating-tests"></a> <a id="source-creating-a-simple-example-test"></a>

```
     // Main.cpp
     
     #if defined(AZ_TESTS_ENABLED)
     #include <AzTest/AzTest.h>
     DECLARE_AZ_UNIT_TEST_MAIN()
     #endif
     
     int main(int argc, char* argv[])
     {
     #if defined(AZ_TESTS_ENABLED)
         INVOKE_AZ_UNIT_TEST_MAIN();
     #endif
     
     // Rest of your program
     
     }
```

**Note**
Since `AZ_TESTS_ENABLED` is only defined within test builds, it makes a handy guard to wrap around test-only code.

1. If necessary, use the `use` parameter in the `wscript` file to link AzTest to the module.
**Note**
This step is usually unnecessary. For nearly every build module, gems included, Waf links AzTest into test builds automatically. The exception is the `LumberyardApp` build module, which is not linked for you. Building a Lumberyard app therefore means linking it by hand.

Just as with the `*_test.waf_files` files, AzTest belongs in a test build only. To express that during linking, add `test_all_use` into the `wscript` configuration, as the following example does.

```
   # HelloWorld wscript
   def build(bld):
   
       bld.CryEngineModule(
           target    = 'HelloWorld',
           vs_filter = 'Engine',
           file_list = 'helloworld.waf_files',
           use       = ['AzCore'],
   
           # Testing
           test_all_file_list = 'helloworld_test.waf_files',
           test_all_use       = ['AzTest'],
```

With those three steps complete, you are ready to produce a test build and run it through the AZ test scanner. Your `HelloWorld` library or executable will show up in the report, though it has no tests at this stage.

### Creating Tests

Once your module is set up for testing and the AZ test scanner can see it, you can begin authoring tests for it. The GoogleTest and GoogleMock documentation covers test authoring in depth. What follows highlights the traits that are particular to AzTest.

### Creating a Simple Example Test

With AzTest, your test files should include only `AzTest.h` rather than GoogleTest and GoogleMock directly, as shown here.

```
// HelloWorldTests.cpp

#include <AzTest/AzTest.h>
#include "HelloWorld.h"

TEST(HelloWorldTests, HelloWorld_ReturnsHelloWorld)
{
    // Call HelloWorld() and compare it to the expected C-string
    ASSERT_STREQ("Hello World!", HelloWorld());
}
```


Prerequisites: [owning command, object or section context](overview.md), [full section setup and conditions](configuring-your-module-for-testing.md).
