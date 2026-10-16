# Debugging Lua Scripts

<a id="source-debugging-lua-scripts"></a> <a id="source-debugging-lua-scripts-1"></a> <a id="source-logging-to-the-console"></a> <a id="source-using-an-assert-to-detect-potential-issues"></a> <a id="source-communicating-errors"></a> <a id="source-displaying-a-warning-when-user-attention-is-required"></a>

Lumberyard hands Lua scripts a handful of functions that smooth out debugging.

### Logging to the Console

Send text to Lumberyard Editor and the game console by calling the `Debug.Log()` function.

The `Debug.Log()` function is put to use in the following example.

```
local LoggingTest = { }
function LoggingTest:OnActivate()
    componentName = "MyComponent"
    Debug.Log(componentName .. " has been activated.")
end

return LoggingTest
```

### Using an Assert to Detect Potential Issues

Call the `assert` function to surface an error message in the console when you spot conditions that could lead to a fault during execution. It accepts two arguments: a condition that resolves to true or false, plus a message to print should that condition be false.

The `assert` function is put to use in the following example.

```
function SampleScript:DoStuff()
    -- This value should never be negative
    assert( self.positiveValue >= 0, "Expected a positive value! Got: " .. self.positiveValue )
end

-- Console output when the value of self.positiveValue is -5:
-- [Error] Lua error (2 - [string "q:/lyengine/branches/systems/dev/samplespro..."]:61: Expected a positive value! Got: -5) during call samplescript:DoStuff
```

### Communicating Errors

Call the `Debug.Error()` function to print an error in the console and stop the current script function from running further. This does not stop the whole script from running. Should you have active handlers in place, the engine can still call them as it posts notifications. Argument-wise, `Debug.Error()` mirrors `Debug.Assert`, accepting a condition together with a message. The message shows up in bright red, and execution stops only when the condition is false.

The `Debug.Error()` function is put to use in the following example.

```
function SampleScript:CheckAndError()
    -- This value should never be negative
    Debug.Error( self.positiveValue >= 0, "Detected a negative value: " .. self.positiveValue )
end

-- Console output when the value of self.positiveValue is -5:
-- [Error] Error on argument 0: Detected a negative value: -5
```

### Displaying a Warning When User Attention Is Required

A script condition can arise that does no harm to how the script runs yet might be worth letting the user know about. The `Debug.Warning()` function takes arguments much like the `Error` and `Assert` functions, but it simply prints an orange warning message in the console. Execution carries on uninterrupted.

The `Debug.Warning()` function is put to use in the following example.

```
function SampleScript:CheckValue()
    -- This value should probably never be negative
    Debug.Warning( self.positiveValue >= 0, "Detected a negative value: " .. self.positiveValue )
end

-- Console output when the value of self.positiveValue is -5:
-- [Warning] Warning on argument 0: Detected a negative value: -5
```
