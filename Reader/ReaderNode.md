# Nodes
Get the node as [SavannahXmlNode](./Node).

## Sample XML
```xml
<?xml version="1.0" encoding="UTF-8"?>
<ServerSettings>
  <property name="ServerName" value="My Game Host">
    Whatever you want the name of the server to be.
  </property>
  <property name="ServerName2" value="My Game Host">
    Whatever you want the name of the server to be.
  </property>
  <property name="ServerDescription" value="A 7 Days to Die server">
    Whatever you want the server description to be, will be shown in the server browser.
  </property>
  <property name="ServerWebsiteURL" value="">
    Website URL for the server, will be shown in the serverbrowser as a clickable link.
  </property>
</ServerSettings>
```

## Get the root node
```cs
var root = reader.GetAllNodes();

Console.WriteLine(root.TagName);
Console.WriteLine(root.ChildNodes.FirstOrDefault()?.TagName);
```
```
> ServerSettings
> property
```

## Get some nodes
Get some nodes as IEnumerable\<SavannahXmlNode\>.
```cs
var nodes = reader.GetNodes("/ServerSettings/property[contains(@name, 'ServerName')]");
foreach (var node in nodes)
    Console.WriteLine(node.Attributes.FirstOrDefault()?.Value);
```
```
ServerName
ServerName2
```

## Get the node
```cs
var node = reader.GetNode("/ServerSettings/property[contains(@name, 'ServerName')]");
Console.WriteLine(node.Attributes.FirstOrDefault()?.Value);
```
```
ServerName
```