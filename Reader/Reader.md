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