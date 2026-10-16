# gather_writable_check_list: gather_writable_check_list

<a id="source-gather_writable_check_list"></a>

Ahead of an update operation, the `gather_writable_check_list` hook function runs to assemble a list of writable files. Should any of the local files due for update be read-only, resource manager offers the user a chance to make them writable (for example, through a source control system).

****

| Parameter | Description |
| --- | --- |
| check_list | A list of the full paths of writeable files. |
