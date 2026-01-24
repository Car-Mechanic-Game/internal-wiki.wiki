This is a WIP document, generally based of the Unreal Engine's documented code standards : https://dev.epicgames.com/documentation/en-us/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine

## Class Organisation
- Header files (`.h`) should be in the `/Public` directory if the definitions are needed by other modules otherwise the class is explicitly private.
- Implementation files (`.cpp`) should always be in the `/Private` directory.
- Class decelerations should be done in the following order: `public` > `protected` > `private`.

## Copyright Notice
- Ensure all files have the copyright notice, this should be pre-populated.
- The notice should follow the format `[creation year]-[optionally updated year] [company name]. All rights reserved.`
- You only need to put the updated year if it is not the same as the creation year (eg. `2026-2027`)

## Naming Conventions
- We use PascalCase which capitalises the first letter of every word, including the first.

## Comments
- All functions should have a clear description of their purpose as a comment above its declaration in the header file (_this will make it show in intellisense too_).
- Code should be self-documenting, it should be easy to read and understand what it does.
- Comments should be useful to add context
- Comments need to be updated too, if the code changes, the comments should. This also means that comments should be easy to update.

## Constants
- Use constants if you don't expect a value to change.
- Flag methods as constant if they don't modify the object.

## Control Flow
- Where possible, try to use negative cases that exit early instead of massive nested if-statements.
- Always add a `default` case with a `break` in a switch statement.

## Dependencies
- All header files should include `#pragma once` at the top under the copyright statement to prevent duplicate includes.