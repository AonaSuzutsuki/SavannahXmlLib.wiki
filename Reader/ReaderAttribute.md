# Attributes
## Get attributes
Get some attributes as IEnumerable\<string\>.
```cs
var names = reader.GetAttributes("name", "/ServerSettings/property");
```

## Get the attribute
```cs
var name = reader.GetAttribute("name", "/ServerSettings/property");
```