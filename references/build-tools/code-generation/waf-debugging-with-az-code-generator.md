# Waf Debugging with AZ Code Generator

<a id="source-waf-debugging-with-az-code-generator"></a> <a id="source-waf-debugging-with-az-code-generator-1"></a> <a id="source-prerequisites-1"></a> <a id="source-identifying-and-configuring-debug-output"></a> <a id="source-debugging-wscript-configuration"></a> <a id="source-debugging-az_code_gen-task-creation"></a> <a id="source-debugging-az_code_gen-task-execution"></a>

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

The integration output of Waf's Python scripts can be stepped through with PyCharm and a handful of well-placed debugging entry points. For background on Waf integration itself, see [AZ Code Generator Integration with Waf ](az-code-generator-integration-with-waf/basic-integration.md).

**Topics**
+ [Prerequisites ](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-waf-debugging.md#az-code-gen-waf-debugging-prerequisites)
+ [Identifying and Configuring Debug Output](waf-debugging-with-az-code-generator.md)
+ [Setting Up PyCharm for Debugging Waf](../waf/setting-up-py-charm-for-debugging-waf.md)

### Prerequisites

To begin, follow the [Setting Up PyCharm for Debugging Waf ](../waf/setting-up-py-charm-for-debugging-waf.md) instructions. Until the PyCharm debugger is set up to debug `lmbr_waf`, you can't go any further.

### Identifying and Configuring Debug Output

Every bit of AZ Code Generator Waf integration output carries an `az_code_gen` prefix. For extra output spanning both task creation and task execution, append `--zones=az_code_gen` to the Waf command line. That surfaces the commands invoking AZ Code Generator, which is handy when debugging the AZ Code Generator utility itself. For more, see [Debugging the AZ Code Generator Utility](debugging-the-az-code-generator-utility/prerequisites.md).

### Debugging Wscript Configuration

When chasing most configuration problems, your best move is to drop a breakpoint into the `create_code_generator_tasks` method in `dev\Tools\Build\waf-<version>\lmbrwaflib\az_code_generator.py` . Every `wscript` file that uses the `az_code_gen` feature ends up calling this method. It reads the supplied passes directly and spins up an `az_code_gen` task for each input file within each pass.

### Debugging `az_code_gen` Task Creation

Creating `az_code_gen` tasks falls to the `create_az_code_generator_task` feature. It pulls together most of the information and loads it into the task. So that it runs ahead of the other tasks, every task gets attached to the `az_code_gen_group` Waf task.

### Debugging az_code_gen Task Execution

Two spots matter during task execution: the `run` and `handle_code_generator_output` commands.

What `run` does is take whatever information is available and produce a Clang-style arguments file marked with the `@` symbol. That arguments file then goes to the AZ Code Generator utility on the command line.

`handle_code_generator_output` - AZ Code Generator hands back a JSON object carrying one or more entries, which `handle_code_generator_output` parses. Should the utility return an invalid, non-JSON response after hitting errors mid-execution, the Waf task surfaces the error message `No JSON-Object could be decoded`. To pin down which return value couldn't be handled, run the command on its own outside Waf.
