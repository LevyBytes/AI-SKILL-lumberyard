# Debugging Waf: Debugging Waf, Troubleshooting

<a id="source-debugging-waf"></a> <a id="source-debugging-waf-1"></a> <a id="source-troubleshooting"></a>

When the trouble you hit has nothing to do with configuration, the next move is to debug the Waf library internals. Getting a Python callstack generally means debugging within `\dev\Tools\Build\waf-version\waflib`.

PyCharm, a Python development IDE, lets you navigate to the offending file, drop a breakpoint, and press the bug icon to begin debugging. Be aware that running under PyCharm can slow execution down.

Indexing of files kicks off when you open the root directory. PyCharm lets you mark folders to leave out of the project structure, as the example image illustrates.

You can equally debug this the same way you would treat any native Visual Studio solution-based project. Right-click whichever project you intend to debug and choose **Set as Startup Project**. From there, carry on debugging in your usual way. Should a warning appear claiming the _WAF_ project is outdated while your own project is already current, click **No** rather than rebuilding.

### Troubleshooting

Debugging Waf gets awkward once you run several jobs at once (`--jobs=12`, for instance). Drop to `--jobs=1` to switch multi-threading off.

With IncrediBuild active, the debugger fails to hit every break point reliably. Turn IncrediBuild off while you debug Waf.
