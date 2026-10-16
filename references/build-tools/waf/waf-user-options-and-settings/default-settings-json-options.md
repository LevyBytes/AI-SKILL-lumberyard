# Waf User Options and Settings: default_settings.json Options

<a id="source-default_settingsjson-options"></a>

The tables below lay out the options defined in the `default_settings.json` file.

**Build Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| copy_3rd_party_pdbs | --copy-3rd-party-pdbs | Pulls `.pdb` debugging files over from third-party libraries.  Turning this on raises how much memory your Visual Studio environment consumes. | True |
| crash_handler_token | --crash-handler-token | The token applied when you submit crash reports. |  |
| crash_handler_url | --crash-handler-url | The endpoint to which crash reports are submitted. |  |
| enable_dynamic_file_globbing | --enable-dynamic-file-globbing | Turns on file globbing across every build operation, doing it just once at configure time.  Heavy reliance on file globbing drags down build performance. | False |
| enable_link_time_optimization | --enable-link-time-optimization | When true, turns on link-time optimization and code generation for the performance and release configurations. | False |
| enable_memory_tracking | --enable-memory-tracking | Turns on the `AZCORE_ENABLE_MEMORY_TRACKING` define so the Memory Driller can run and trace every allocation.  Expect a heavy hit to execution times from this. | False |
| enable_msvc_timings | --enable-msvc-timings | Turns on timing output for msvc compile and link steps. | False |
| enable_whole_program_optimization | --enable-whole-program-optimization | When set to True, turns on whole-program optimization for the performance and release builds. | False |
| external_crash_reporting | --external-crash-reporting | Zips and uploads symbols and builds the client with external crash reporting on. Whatever value you set becomes an extra build tag forwarded to the crash reporter system. |  |
| gems_optional | --gems-optional | Lets projects build even without gems.json files. | False |
| generate_debug_info | --generate-debug-info | Produces debug symbols plus .pdb files for the build. | True |
| generate_map_file | --generate-map-file | Produces a map file at link time when the platform allows it. | False |
| generate_sig_debug_output | --sig-delta -s | Emits debug output revealing which signature changes forced a task to rerun. | False |
| layout_binaries_only | --layout-binaries-only | Refreshes only the binaries within an existing layout. Helps programmers iterate quickly. | False |
| layout_hard_linking | --layout-hard-linking | When true, a layout uses hard links instead of full file copies. | True |
| layout_include_pdbs | --layout-include-pdbs | Pulls the .pdb files in when binaries are added to the layout. | False |
| max_parallel_link | --max-parallel-link | Caps how many C++ link operations run at once. | 2 |
| packaged_build_time | --packaged-build-time | A float recording when the build got packaged. |  |
| product_sku | -product-sku | Sets a project-wide define named `PRODUCT_SKU`_value. Where the chosen value lands affects the build and read locations of .pak files and which platform resources from the gem\resources\ directory get used. For a demo build, say, you might set product_sku = demo; once `PRODUCT_SKU`_demo exists, systems can be switched off according to its value. | default |
| symbol_token | --symbol-token | The token applied when uploading symbols. |  |
| uber_file_size | --uber-file-size | The largest content size allowed for auto-generated uber files. | 307200 |
| upload_symbol_list | --upload-symbol-list | The set of symbol patterns to upload for crash reporting. |  |
| use_crcfix | --use-crcfix | Runs the crcfix tool so CRCs in `AZ_CRC` macros are precomputed. | True |
| use_debug_code_generator | --use_debug_code_generator | Picks the code generator in the \Bin64xxxx.Debug directory rather than the one in \Bin64xxxx. | False |
| use_precompiled_header | --use-precompiled-header | Applies a precompiled header during compilation wherever it fits. | True |
| use_uber_files | --use-uber-files | Compiles using uber files. | False |
| version | --force-version | The game project version baked into the game launchers. | 0.0.0.0 |
| win_build_renderer | --win-build-renderer | The renderer type chosen for a monolithic build; either DX11 or DX12. | DX11 |

**Deployment Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| deploy_projects_automatically | --deploy-projects-automatically | Fires the deploy command on its own after every build. | True |

**Game Projects**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| enabled_game_projects | --enabled-game-projects | A comma-separated set of game projects switched on for compiling. The default candidate values are listed in the AWS documentation. | CloudGemSamples, StarterGame |

**IncrediBuild Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| auto_update_incredibuild_settings | --auto-update-incredibuild-settings | Tries on its own to patch the IncrediBuild registry entries when needed. Those registry edits are what let IncrediBuild operate correctly alongside the Waf build system. | False |
| incredibuild_max_cores | --incredibuild-max-cores | Caps how many processes IncrediBuild spawns. | 128 |
| incredibuild_profile | --incredibuild-profile | Which IncrediBuild configuration value gets loaded for IncrediBuild builds. Leave it blank and the value is produced automatically. |  |
| use_incredibuild | -i --use-incredibuild | Relies on IncrediBuild when it's available.  At a minimum, Windows PC builds need the Make and Build tools package, and Android builds also call for the Dev Tools Acceleration package. | False |

**Misc Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| bootstrap_third_party_override | --3rdpartypath | An optional way to hand the \3rdParty directory location to the bootstrap process. |  |
| bootstrap_tool_param | --bootstrap-tool-param | A value the Lumberyard Setup Assistant writes to tell Waf which platforms to turn on.  Setup Assistant configures this for you, so leave it alone rather than editing it by hand. |  |
| has_server_configs | --has-server-configs | An optional toggle that turns on the _dedicated_server configurations. | True |
| has_test_configs | --has-test-configs | An optional toggle that turns on the _test configurations. | True |
| max_cores | --max-cores | How many parallel processes local builds use. Provide a specific value to cap the cores. Setting it at or below 0 lets the build draw on as many cores as the available hardware can supply. | 0 |

**Packaging Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| copy_assets | --always-copy-assets | Applies only to iOS and macOS. As the packaging command runs, every specified asset is copied into the package, debug and profile builds included. | False |
| package_projects_automatically | --package-projects-automatically | Where it's supported, runs the packaging command on its own following each build. Android, iOS, and macOS all support this. | True |
| run_xcode_for_packaging | --runxcode-for-packaging | Applies only to iOS and macOS. While packaging, invokes xcode_* from the command line so the iOS and macOS app bundle resources get generated. | True |

**Visual Studio Project Generator**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| default_project | --visual-studio-solution-default-project | Which Visual Studio project is the default when the solution user options (.suo ) file doesn't set one. | Editor |
| msvs_version | --msvs-version | Which Visual Studio solution version Project Configurator generates for a new project. | 15 |
| specs_to_include_in_project_generation | --specs-to-include-in-project-generation | Which Waf [spec files](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-files-spec-file.md) are folded into Visual Studio solution generation. | all, game, game_and_engine |
| visual_studio_solution_folder | --visual-studio-solution-folder | The directory name where the generated Visual Studio solution is kept. | Solutions |


Prerequisites: [owning Waf User Options and Settings context](default-settings-json.md).
