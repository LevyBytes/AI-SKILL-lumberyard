# Adding User Settings to Waf: Validator Function, Hinter Function

<a id="source-validator-function"></a> <a id="source-hinter-function"></a>

Although Waf needs only the getter, implementing additional functions such as the validator lets you check input or hand the GUI something richer than raw strings.

Keep to these guidelines:
+ Implement the `@register_verify_attribute_callback` function and name it **verify_(*your_option_name*)**.
+ Pass into the function the value parameter, which is the current raw value.
+ Return a tuple of Bool, String, ErrorString. The first bool specifies whether or not validation is okay.

The validator sample below guards against tripping the duplicate check (such as a list like "SamplesProject,SamplesProject,SamplesProject") or supplying an unacceptable list (such as "ASDJASUIDIASJDA").

```
@register_verify_attribute_callback
def verify_enabled_game_projects(ctx, option_name, value):
    """ Configure all Game Projects which should be included in Visual Studio """
    if not value:
        return True, "", "" # its okay to have no game project
    if (len(value) == 0):
        return True, "", ""
    if (value[0] == '' and len(value) == 1):
        return True, "", ""
    project_list = ctx.game_projects()
    project_list.sort()
    project_input_list = value.strip().replace(' ', '').split(',')
    # Get number of occurrences per item in list
    num_of_occurrences = Counter(project_input_list)
    for input in project_input_list:
        # Ensure spec is valid
        if not input in project_list:
            error = ' [ERROR] Unkown game project: "%s".' % input
            return (False, "", error)
        # Ensure each spec only exists once in list
        elif not num_of_occurrences[input] == 1:
            error = ' [ERROR] Multiple occurrences of "%s" in final game project value: "%s"' % (input, value)
            return (False, "", error)
    return True, "",
```

### Hinter Function

The optional hinter function is how Waf feeds the GUI a list of available options. It comes in handy, for instance, when you have a string list that allows one or several values constrained to specific choices (enums).

Keep to these guidelines:
+ Implement the `@register_hint_attribute_callback` function and name it **hint_(*your_option_name*)**.
+ Ignore the value parameter passed, which is the current value.
+ Return a tuple of display value list, actual value list, help text list, multi or single. All three input lists should be the same length. The values in these lists are what's displayed in the GUI, the values to set if selected, and the text to display as extra information for an option, respectively.

A hinter function looks like the example below.

```
@register_hint_attribute_callback
def hint_enabled_game_projects(ctx, section_name, option_name, value):
    """ Hint list of specs for projection generation """
    project_list = ctx.game_projects()
    project_list.sort()
    desc_list = []
    for gameproj in project_list:
        desc_list.append(ctx.get_launcher_product_name(gameproj))
    return (project_list, project_list, desc_list, "multi")
```

To watch how Waf applies hinting, launch Waf in GUI mode and run this command: `lmbr_waf.bat show_option_dialog`

An options dialog box appears, which you can inspect to see hinting in action.


Prerequisites: [owning command, object or section context](overview.md).
