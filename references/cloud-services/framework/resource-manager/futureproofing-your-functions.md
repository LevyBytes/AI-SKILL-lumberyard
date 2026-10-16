# Futureproofing Your Functions: Futureproofing Your Functions

<a id="source-futureproofing-your-functions"></a>

Whenever you author a hook function, make Python's `**kwargs` construct its final argument. With that in place, your function can quietly take in (and disregard) any arguments that later versions of resource manager might tack on after you wrote it.

Imagine, for instance, that resource manager hands your hook function `arg_a` and `arg_b` arguments. You'd declare the hook function this way:

```
def a_hook(hook, arg_a, arg_b, **kwargs):
    pass  # Add the hook implementation here.
```

Down the road, when resource manager introduces an `arg_c` argument, your hook function keeps working. It still takes `arg_a` and `arg_b`, yet can disregard `arg_c` since `arg_c` came in through the `kwargs` parameter.
