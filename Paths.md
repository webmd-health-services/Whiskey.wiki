Many tasks take in paths. Whiskey resolves most paths before they are passed to a task (task authors can change this behavior so read each task's docs).

Paths are resolved relative to the current working directory. By default, this is the same directory as the current build's whiskey.yml file. You can change the working directory by using the [WorkingDirectory common task property](Common-Task-Properties#workingdirectory). 

Whiskey also converts directory separator characters in paths to the preferred separator of the build's current platform, so users can use whatever separator they want.

Paths are passed to tasks as relative paths.

By default, paths must exist and must be under the build root. Some tasks can change these defaults. Refer to each task's documentation for what it expects.