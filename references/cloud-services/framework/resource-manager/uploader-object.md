# Uploader Object: Uploader Object

<a id="source-uploader-object"></a>

An `Uploader` object function lets you push content into the project global area of the project's `Configuration` bucket. `Uploader` object instances are handed to the hook functions `before_project_update`, `after_project_update`, `before_resource_group_update`, and `after_resoruce_group_update`.

****

| Name | Description |
| --- | --- |
| context | The current Context object. |
| bucket | The name of the project's Configuration bucket. |
| key | The object name prefix applied when uploaded objects get named. |
| upload_content(name, content, description) | Pushes up the supplied content, naming the object key + '/' + name. The user sees a description of what was uploaded. |
| upload_file(name,path) | Pushes up a file using key + '/' + name as the object name. |
| upload_dir(name, path, alternate_root = None) | Uses key + '/' + name as the base object name to recursively push up a directory's contents. When alternate_root isn't None, the value given is used as the object name prefix in place of key. |
| zip_and_upload_directory(directory_path, file_name=None, aggregated_directories=None, aggregated_content=None) | Recursively packs a directory's contents into a `.zip` file. It uploads that file using *key* + '/' + *directory-name*.zip as the object name. The `directory-name` is the name of the directory at the tail of `directory_path`. The `file_name` argument lets you swap out the *directory-name*.zip part of the object name. The `aggregated_directories` argument may be an optional dictionary naming the paths of extra directories whose contents go into the `.zip` file. Its keys are the path location inside the `.zip` file where the content lands. The `aggregated_content` argument may be a dictionary holding extra content to put into the `.zip` file. Its keys are the path location inside the `.zip` file where the content lands. |
