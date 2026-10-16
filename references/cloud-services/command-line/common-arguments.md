# Common Arguments: Common Arguments

<a id="source-common-arguments"></a>

On top of their own arguments, most `lmbr_aws` commands accept the following:
+ `--aws-directory {aws}` – Names the `{game}\AWS` directory to use. It defaults to the value of the `sys_game_folder` property from `{root}\bootstrap.cfg` with `AWS` tacked on.
+ `--game-directory {directory}` – Where the game project directory lives. Defaults to `{root}\{game}`, where *{game}* comes from the `sys_game_folder` setting in `{root}\bootstrap.cfg`.
+ `--help` or `-h` – Show the command's help.
+ `--no-prompt` – Suppresses any calls that would ask for input at the command prompt window.
+ `--region-override {AWS_region}` – Name a non-default AWS region to use in your `local-project-settings.json` file.

`--root-directory {root}` – Names the *lumberyard_installation*`\dev` directory. Defaults to the current working directory.
+ `--user-directory {user}` – Where the user cache directory lives. Defaults to `{root}\Cache\{game}\AWS`, where *{game}* comes from the `sys_game_folder` setting in `{root}\bootstrap.cfg`.
+ `--verbose` – Print extra output while commands run.
