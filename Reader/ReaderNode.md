# Nodes
Get the node as [SavannahXmlNode](./Node).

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