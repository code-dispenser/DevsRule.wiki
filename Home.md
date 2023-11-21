<h3>
<img src="https://raw.githubusercontent.com/code-dispenser/DevsRule/main/Assets/icon-64.png" align="center" height="48px"> Welcome to the Devs' Rule library wiki.
</h3>


This wiki is currently the main source of documentation for Devs' Rule. 

The wiki and the demo project within the projects [source code](https://github.com/code-dispenser/DevsRule) 
should be your first point of call when evaluating the library for use in applications.

Please use the menu on your right to select the area of interest.

### Important!

If you are using and/or want to use the native AOT Publish method in .net 8, this breaks the JSON serialization process used by the **'Rule.ToJsonString()'** method as well as the serialization process used by condition events that implement **'ConditionEventBase'**. If you do not use either of these then you will have no issues. If you do want to use these features then the options are, disable AOT Publishing or add the following to your project file:
```
<PropertyGroup>
  <JsonSerializerIsReflectionEnabledByDefault>true</JsonSerializerIsReflectionEnabledByDefault>
</PropertyGroup>
```
