# Tracing: Tracing, Suppressing AZ Trace Messages in Unit Tests

<a id="source-tracing"></a> <a id="source-tracing-1"></a> <a id="source-suppressing-az-trace-messages-in-unit-tests"></a>

**Recommended**: When your code needs tracing, reach for the `AZ_*` tracing macros.

**Reason**: The tracing and error-handling routines emit clear, readable messages about the errors they catch. The `AZ_*` tracing functions also pinpoint the spot in the code where each error happened, which makes debugging easier.

The macros in the `AZ_Tracing` family, along with how each one is used, are listed in the table below.

****

| AZ Tracing Macro | Description |
| --- | --- |
| `AZ_A`ssert | Use for critical errors when the program cannot continue. `AZ_Assert` macros print an error message, the file name and line number where the error occurred, and then break program execution. |
| `AZ_E`rror | Use when an obvious error has occurred but the program can continue safely. `AZ_Error` macros print an error message and the file name and line number where the error occurred. In some environments, `AZ_Error` notifies the user that an error has occurred (for example, in a message box or onscreen message). |
| `AZ_W`arning | Use when an error might have occurred. `AZ_Warning` macros print an error message and the file name and line number of the possible error, but take no other action. |
| `AZ_T`racePrintf | Use for informational purposes only. `AZ_TracePrintf` macros print a message but take no other action. |

To inspect the source, look at `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Debug\Trace.*`.

### Suppressing AZ Trace Messages in Unit Tests

Macros are available for muting AZ trace output. As of Lumberyard version 1.21, the AZ Unit Test framework macros that suppress AZ Trace messages were given renamed equivalents. A later release will retire the old macros.

| Old Macro Name | New Macro Name |
| --- | --- |
| `AZ_TEST_START_ASSERTTEST` | `AZ_TEST_START_TRACE_SUPPRESSION` |
| `AZ_TEST_STOP_ASSERTTEST` | `AZ_TEST_STOP_TRACE_SUPPRESSION` |

Although the earlier macros only held back the *`AZ_E`rror* and *`AZ_A`ssert* trace messages, their names suggested that the application would terminate. The replacement macros behave identically but carry names that describe what they actually do far more accurately.

For the source, refer to `lumberyard_version\dev\Code\Framework\AzCore\AzCore\UnitTest\UnitTest.h`.
