# Writing Tests for AzTest: Creating Unit Tests and Integration Tests

<a id="source-creating-unit-tests-and-integration-tests"></a>

Unit tests are meant to run on their own. They should succeed without leaning on Lumberyard's engine systems or any other assets. Integration tests, by contrast, run alongside the game engine and can reach the engine's systems and assets.

Keeping the two kinds of tests apart prevents surprise failures. Lumberyard achieves this separation by giving each kind its own hook. Mark each test as unit or integration, then call the AZ test scanner to match.

When a test needs no fixture, just swap the `TEST` macro for `INTEG_TEST`, as shown next.

```
// HelloWorldTests.cpp

#include <AzTest/AzTest.h>
#include "HelloWorld.h"

INTEG_TEST(HelloWorldTests, MessageOfTheDay_ReturnsCurrentMessageOfTheDay)
{
    // Call MessageOfTheDay() and compare it to the expected C-string
    // This is an integration test because MessageOfTheDay is stored in a database
    MessageDatabase messageDatabase = HelloWorld::GetTestMessageDatabase();
    ASSERT_STREQ("This is your message for the day!", messageDatabase.MessageOfTheDay());
}
```

When a test does use a fixture, prefix the fixture name with `Integ_` to mark it as integration-only, as shown next.

```
// HelloWorldTests.cpp

class Integ_MessageDatabaseTests : public ::testing::Test
{
protected:
    void SetUp() override
    {
        m_messageDatabase = HelloWorld::GetTestMessageDatabase();
    }

    MessageDatabase m_messageDatabase;
}

TEST_F(Integ_MessageDatabaseTests, MessageOfTheDay_ReturnsCurrentMessageOfTheDay)
{
    ASSERT_STR("This is your message for the day!", messageDatabase.MessageOfTheDay());
}
```

**Note**
A single fixture cannot serve both unit and integration tests. When you want one fixture across both kinds, build a base fixture and derive a subclass for each test type.


Prerequisites: [owning command, object or section context](overview.md).
