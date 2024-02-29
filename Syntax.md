# NidhoggScript Syntax

The used syntax is the exact same as the syntax for Nidhogg's client. Each new line represents new command and each token is separated by space, if you need to use space in one of the parameters please surround the parameter with quotes and the spaces will be added correctly.
As of today, there is no support in variables and returning a value and for this reason the supported commands are:

- Process related commands:
    - Add
    - Remove
    - Clear
    - Hide
    - Unhide
    - Elevate
    - Signature

- Thread related commands:
    - Add
    - Remove
    - Clear
    - Hide
    - Unhide

- Module related commands:
    - Hide

- Driver related commands:
    - Hide
    - Unhide

- File related commands:
    - Add
    - Remove
    - Clear

- Registry related commands:
    - Add
    - Remove
    - Clear
    - Hide
    - Unhide

- Patch command

- Shellcode injection:
    - APC
    - Thread

- DLL injection:
    - APC
    - Thread

- EtwTi patching
- Network related commands:
    - Hide
    - Unhide
    - Clear