# Create ScriptableObject

## Source Code
`stable` https://github.com/RockTomate/Steps/tree/stable/Classes/Assets/CreateScriptableObjectStep.cs
<br>
`develop` https://github.com/RockTomate/Steps/tree/develop/Classes/Assets/CreateScriptableObjectStep.cs

## Brief

Creates an instance of ScriptableObject and saves it as an asset file.

## Input Fields

### General

#### Class Name (required)
The type of the ScriptableObject to create, as the name of the type. For example, passing "Job" would create a RockTomate Job.

#### Asset Path (required)
Path where to save the created scriptable object.

## Output Fields

### Is Success
Returns true if this step has been executed successfully.