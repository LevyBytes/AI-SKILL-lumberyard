# Adding User Settings to Waf: Getter Function

<a id="source-getter-function"></a>

To fetch the value of your new setting and apply any transformations it needs, Waf invokes the getter function.

Keep to these guidelines:
+ Implement the `@register_attribute_callback` function for your type.
+ Match your function name to the property name declared in the `default_settings` file. So a property named **my_setting** requires a function named **my_setting()**.
+ Choose attribute names that are unlikely to conflict.

The getter/setter sample below takes the current value as input and returns it after validation and transformation have been applied. A comma-separated list of values is expected. The first portion of the function returns the value right away, while the latter portion handles Waf running in interactive or GUI mode.

```
@register_attribute_callback
def enabled_game_projects(ctx, section_name, option_name, value):
    """ Configure all Game Projects enabled by user"""
    if ctx.options.execsolution or not ctx.is_option_true('ask_for_user_input'):
        return value
 
    if LOADED_OPTIONS.get('enabled_game_projects', 'False') == 'False':
        return ''
 
    info_str = ['Specify which game projects to include when compiling and generating project files.']
    info_str.append('Comma separated list of Game names, from the project.json root (SamplesProject, MultiplayerProject) for example')
    # GUI
    if not ctx.is_option_true('console_mode'):
        return ctx.gui_get_attribute(section_name, option_name, value, '\n'.join(info_str))
    # Console
    info_str.append("\nQuick option(s) (separate by comma):")
    project_list = ctx.game_projects()
    project_list.sort()
    for idx , project in enumerate(project_list):
        output = '   %s: %s: ' % (idx, project)
        while len(output) < 25:
            output += ' '
        output += ctx.get_launcher_product_name(project)
        info_str.append(output)
    info_str.append("(Press ENTER to keep the current default value shown in [])")
    Logs.info('\n'.join(info_str))
    while True:
        projects = _get_string_value(ctx, 'Comma separated project list', value)
        projects_input_list = projects.replace(' ', '').split(',')
        # Replace quick options
        options_valid = True
        for proj_idx, proj_name in enumerate(projects_input_list):
            if proj_name.isdigit():
                option_idx = int(proj_name)
                try:
                    projects_input_list[proj_idx] = project_list[option_idx]
                except:
                    Logs.warn('[WARNING] - Invalid option: "%s"' % option_idx)
                    options_valid = False
        if not options_valid:
            continue
        projects_enabled = ','.join(projects_input_list)
        (res, warning, error) = ATTRIBUTE_VERIFICATION_CALLBACKS['verify_enabled_game_projects'](ctx, option_name, projects_enabled)
        if error:
            Logs.warn(error)
            continue
        return projects_enabled
```

This next example is simpler: it handles a plain string entry, with no enumerations such as bool and no validation step.

```
@register_attribute_callback   
def out_folder_linux64(ctx, section_name, option_name, value):
    """ Configure output folder for linux x64 """
    if not _is_user_input_allowed(ctx, option_name, value):
        Logs.info('\nUser Input disabled.\nUsing default value "%s" for option: "%s"' % (value, option_name))
        return value
         
    # GUI / console mode
    if not ctx.is_option_true('console_mode'):
        return ctx.gui_get_attribute(section_name, option_name, value)
         
    return _get_string_value(ctx, 'Linux x64 Output Folder', value)
```


Prerequisites: [owning command, object or section context](overview.md).
