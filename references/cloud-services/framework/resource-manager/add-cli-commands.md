# add_cli_commands: add_cli_commands

<a id="source-add_cli_commands"></a>

Extends the command line parser with extra commands. Invoked ahead of command line argument parsing. For command line parsing, Cloud Canvas Resource Manager relies on the Python  module. Commands are sorted into a set of different subparsers. As an example, the commands `lmbr_aws project list-resources` and `lmbr_aws deployment list` use the subparsers `project` and `deployment`, which respectively declare a `list-resources` and a `list` command.

****

| Parameter | Description |
| --- | --- |
| subparsers | The subparser collection object that the argparse add_subparsers function returns. Use the hook function to attach a subparser to the collection, then attach the commands to that subparser. |
| add_common_args | Attaches a set of shared arguments to a command. The arguments this function adds are below. For what these arguments do, see [Using the Cloud Canvas Command Line](../../command-line/using-the-cloud-canvas-command-line.md). `--aws-access-key` `--aws-secret-key` `--profile` `--assume-role` `--root-directory` `--game-directory` `--aws-directory` `--user-directory` `--verbose` `--no-prompt` These shared arguments are handled by `lmbr_aws`. The hook seldom processes these options. This function can take these parameters: `parser` – the `argparse` parser object the arguments get attached to. `no_assume_role` – `True` says the `--assume-role` shared argument isn't added; `False` says it is. |
