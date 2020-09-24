# Create Reader
## Create a reader from file

```cs
var reader = new SavannahXmlReader("file.xml");
// Set false 2nd arg if you want comments.
var reader = new SavannahXmlReader("file.xml", false);
```

## Create a reader from Stream

```cs
using var stream = new FileStream("file.xml");
var reader = new SavannahXmlReader(stream);
// Set false 2nd arg if you want comments.
var reader = new SavannahXmlReader(stream, false);
```

# Declaration
## Get a declaration text.
Get a declaration without "\<\?xml" and "\?\>" as string.

```cs
var declaration = reader.Declaration;
Console.WriteLine(declaration);
```
```
> version="1.0" encoding="UTF-8"
```
This declaration is used in SavannahXmlWriter.


# Nodes
Get the node as [SavannahXmlNode](../Node/Node.md).


## Get the root node
```cs
var root = reader.GetAllNodes();
```

## Get some nodes
Get some nodes as IEnumerable\<SavannahXmlNode\>.
```cs
var nodes = reader.GetNodes("/ServerSettings/property[contains(@name, 'ServerName')]");
```

## Get the node
```cs
var nodes = reader.GetNode("/ServerSettings/property[contains(@name, 'ServerName')]");
```


# Attribute
## Get attributes
Get some attributes as IEnumerable\<string\>.
```cs
var names = reader.GetAttributes("name", "/ServerSettings/property");
```

## Get the attribute
```cs
var name = reader.GetAttribute("name", "/ServerSettings/property");
```


# Value
## Get values
Get some values as IEnumerable\<string\>.
```cs
var values = reader.GetValues("/ServerSettings/property");
```

## Get the value
```cs
var value = reader.GetValue("/ServerSettings/property");
```