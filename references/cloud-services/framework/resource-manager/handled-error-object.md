# HandledError Object: HandledError Object

<a id="source-handlederror-object"></a>

A `HandledError` object is a Python `Exception` object. Inside a hook function you can use it to surface an expected error without generating a stack trace. As a rule, resource manager treats other exception kinds as unexpected errors and may surface extra debug detail that users aren't meant to see for expected errors.

The `AWSResourceManager.errors` module (`\dev\Tools\lmbr_aws\AWSResourceManager\errors.py`) is where the **HandledError** class is defined. The example below shows how to make an instance.

```
from AWSResourceManager.errors import HandledError

def my_function():
    if something_is_wrong:
        raise HandledError('Something is wrong.')
```
