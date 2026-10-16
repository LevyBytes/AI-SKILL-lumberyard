# Writing Tests for AzTest: Using Global Environments

<a id="source-using-global-environments"></a>

For testing a module, spinning up some global variables or mocks is frequently handy. Within Lumberyard that could mean standing up memory allocators or a test system environment. Because AzTest builds on top of what GoogleTest offers, the AzTest environments are what you must use.

Defining an AzTest global environment looks like this:

```
// HelloWorldTestMain.cpp

#include <AzTest/AzTest.h>

class HelloWorldEnvironment : public AZ::Test::ITestEnvironment
{
protected:
    void SetupEnvironment() override
    {
        // Environment setup here
    }
    void TeardownEnvironment() override
    {
        // Environment teardown here
    }
};
```

The environments are initialized through the test hooks introduced earlier. Because those macros are variadic, you can stand up as many environments as you need. The example below initializes the environment defined just above.

```
// HelloWorldTestMain.cpp

#include <AzTest/AzTest.h>

class HelloWorldEnvironment : public AZ::Test::ITestEnvironment
{
protected:
    void SetupEnvironment() override
    {
        // Environment setup here
    }
    void TeardownEnvironment() override
    {
        // Environment teardown here
    }
}

AZ_UNIT_TEST_HOOK(new HelloWorldEnvironment);
```

**Note**
The environment has to be dynamically allocated ahead of passing it to the macro, which leaves you in full command of how environments come to life at runtime.
Ordering matters as well. An environment listed earlier is set up sooner and torn down later — important whenever one global environment relies on another that is already standing.


Prerequisites: [owning command, object or section context](overview.md).
