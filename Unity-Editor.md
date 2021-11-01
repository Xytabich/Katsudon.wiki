### Basic editors
#### UdonBehaviour Editor

[[img/inspector-info.png]]
1) Proxy inspector - Almost all standard operations are supported, except for custom items in the popup menu and changing the order of the script in the inspector by drag-and-drop.
1) UdonBehaviour drag-and-drop handle - used to drag reference to scripts or change the order of the script in the inspector
3) UdonBehaviour settings
4) Proxy editor - standard or custom proxy editor

Editing of several objects at the same time is supported.

The proxy server is marked with an orange line on the left, so you can always recognize it.

#### Script inspector
If the script is part of the katsudon assembly, then a link to the compiled program is shown.

[[img/script-inspector.png]]

#### Program inspector
If this program was compiled by katsudon, a link to the script is shown.

[[img/program-inspector.png]]

Additionally, a button "Show disassembly" has been added for all programs, which will open a window for viewing the program and the values ​​of variables.

[[img/program-disassembler.png]]

#### Exceptions parser
There are 2 options:
1) Built into the editor, if errors related to katsudon scripts appear in the console, an additional message will be displayed with a link to the script and a line.
2) Parsing window (menu `Katsudon/Udon Exceptions Parser`) - if you need to parse the log file from VRChat - specify the path to the file and click" Parse ". All errors related to katsudon will be shown.
You can also directly specify the Guid and the position of the opcode to display a link to a script and a string.

[[img/exceptions-parser.png]]

The parser supports simple stack traces for inline methods.

#### Unity events
For Unity events, an editor was made that displays a list of events that can be sent to the script. When an event is selected, the SendCustomEvent function with the event name will be automatically substituted.

[[img/unity-event.png]]

#### Optional
- Menu `Katsudon/Force Rebuild` - forcibly recompile all assemblies
- Menu `Katsudon/Refresh Udon Cache` - forcibly refresh the cache file` Katsudon/Cache/UdonPartsCache.cs`
- Menu `Katsudon/Convert Scene` - Converts all scripts from Katsudon assemblies on scene to UdonBehaviour. This may be needed if you want to convert a scene from other projects.

### How proxy works
For every UdonBehaviour using Katsudon, a proxy script is created on the stage. This is the same script that was used to compile the program, but it is not saved on the stage and is hidden.
This proxy is used for several purposes:
- Displaying a suitable editor for UdonBehaviour (including custom editors are supported)
- Displaying gizmos if the script has OnDrawGizmos/OnDrawGizmosSelected functions
- Display in the list of links of objects on the scene

Serialization of custom data types requires an explicit definition of the position of the field in the type, since custom types are packed into an array when used in Udon. The `[FieldPosition (...)]` attribute is used to indicate the position. It is undesirable to change the sequence number of a field after its declaration, as this may lead to the reset of this field.

If Unity registers changes to proxy serializable fields, those changes will be propagated to UdonBehaviour.
If you have a custom script to modify the proxy, use `EditorUtility.SetDirty` to add the proxy to the copy queue.
Or you can use the `ProxyUtils.CopyFieldsToBehaviour` method if you need to pass values ​​instantly.

If you have a proxy method that does not need to be compiled, mark it with the `[Conditional("UNITY_EDITOR")]` attribute. The `UNITY_EDITOR` definition symbol has no effect on Katsudon compilation.

**Note:** at the moment there is a bug due to which the internal state of some data types (arrays and classes) can be overwritten with an incorrect one when changing the proxy. This is due to the fact that the proxy does not always know the state of the object, so if you have similar types in the behaviour, use the "Pull Values From Behaviour" menu in the proxy. This will get the current state of the behaviour.

### Writing custom modules for Katsudon
This feature has not yet been documented, as some parts are planned to be reworked.
If you still want to add your own add-ons for the compiler, you can use the modules implemented in Katsudon as an example.

If you have Katsudon dependent code, you can use the `VRC_KATSUDON` definition symbol.