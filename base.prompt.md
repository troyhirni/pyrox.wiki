The base.prompt module's Prompt class wraps any python object in a command-line interface. The first word on each line is taken as a method or property as the wrapped object. Additional values, if any, are arguments.

The interface is pretty limited, but it can be fun to use.

### Examples

    from pyrox.base import prompt, fs
    p = prompt.Prompt(fs.Dir())
    p.prompt()
    

At this point you'll be presented with a prompt. Enter method names and their arguments. Commands you enter will be executed and the results printed.

WARNING: the "rm" command does permanently delete specified files or files matching patterns.






