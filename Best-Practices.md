# Best Practices

To keep the SCED codebase maintainable and reviewable, contributors should follow these expectations for every submission. The rules below are split into Hard and Soft requirements.

Soft requirements are guidance: most changes should follow them, and exceptions are allowed when they make sense. Hard requirements are stricter and should only be skipped with a strong justification.

Please read this carefully before submitting changes.

# Hard Requirements
## Coding Style
Source files should use camelCase naming and two-space indentation.

Code should also follow normal good practices: variables should have clear names, logic should be locally scoped when possible, and functions should be small, focused, and easy to reason about.

## No Extraneous Files in PRs
Tabletop Simulator can introduce small formatting or object-value changes even when a file was not intentionally edited. TTSModManager helps reduce that noise, but some changes may still slip through. Any accidental or irrelevant changes should be removed before a PR is submitted so that only files relevant to the requested change remain.

## No Script Code on Objects
Source code should live in a separate file under the `src/` tree instead of being embedded directly in TTS objects. The Lua script on an object should be limited to a `require()` call that includes the relevant code.

**Exception:** Objects that share a script may place variables before the `require()` to provide configuration for the included file. [Example](https://github.com/Chr1Z93/SCED/blob/main/src/playercards/cards/FalseCovenant.ttslua)

## Cross-Object Access
Objects that need to interact with other objects should do so through our API pattern. Direct access through `getVar()`, `setVar()`, `getTable()`, `setTable()`, or `call()` is strongly discouraged because it creates tight coupling between objects and makes future maintenance harder.

### Object API Pattern
In TTS, object-to-object access often looks like this:
```
local someObj = getObjectByGUID("abc123")
someObj.call("someFunction")
```

This design is fragile for a few reasons:
1. It creates direct coupling between objects.
2. It is difficult to find every place that references a given object.
3. Changing a GUID risks breaking multiple references at once.

To avoid this, SCED uses a delegate/API pattern that centralizes access.

**SomeObjApi.ttslua**
```lua
do
 local someObjGuid = "abc123"
 local SomeObjApi = {}

 SomeObjApi.someFunction = function(val1, val2)
  return getObjectFromGUID(someObjGuid).call(
    "someFunction",
    { v1 = val1, v2 = val2 })
 end

 return SomeObjApi
end
```

**MyObj.ttslua**
```lua
local someObjApi = require("src/core/SomeObjApi")

function doSomethingElse()
 someObjApi.someFunction(5, 2)
end
```

This approach keeps access to `SomeObj` isolated in one place, makes refactors safer, limits the scope of coupling, and gives a single place to manage GUID changes.

API files should be `require`'d at the top of the file or scope and sorted alphabetically.

# Soft Requirements
## Limit Use of Tags
Tags are useful, but too many can make objects and scripts difficult to maintain. Add tags only when they are the clearest or only practical choice for the feature being implemented.

## Keep changes focused
Prefer small, well-scoped pull requests over large rewrites. It is much easier to review and maintain targeted changes that handle one problem clearly.

## Document the intent
When something is non-obvious, add comments or documentation that explain the reasoning. Future contributors will be grateful, and maintainers can review the intent more easily.
