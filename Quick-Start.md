## Deserialization

An existing ReqIF document can be deserialized to an object graph using the `ReqIFDeserializer` class that implements the `IReqIFDeserializer` interface. The `IReqIFDeserializer` interface exposes one method, the Deserialize method. The Deserialize method returns a ReqIF object that is the root node of a ReqIF document. The following code snippet demonstrates how to deserialize a ReqIF document without XML schema validation. 

```
public void Deserialize()
{
    var path = "some-file-path.reqif";                        
    var deserializer = new ReqIFDeserializer();
    var reqif = deserializer.Deserialize(path).Single();
    var header = reqif.TheHeader.FirstOrDefault();;
    var content = reqif.CoreContent.FirstOrDefault();
}
```

The following code snippet demonstrates how to deserialize using XML schema validation.

```
public void Deserialize()
{
    var path = "some-file-path.reqif";                        
    var deserializer = new ReqIFDeserializer();
    var reqif = deserializer.Deserialize(path, true, this.ValidationEventHandler);
    var header = reqif.TheHeader.FirstOrDefault();;
    var content = reqif.CoreContent.FirstOrDefault();
}

public void ValidationEventHandler(object sender, ValidationEventArgs validationEventArgs)
{
    throw validationEventArgs.Exception;
}
```

## Serialization

The `ReqIFSerializer` class that implements the `IReqIFSerializer` interface is used to serialize a requirements specification to a reqif document. A ReqIF object, and it's content, can be constructed using the ReqIFSharp library. The following snippet demonstrates how this can be achieved.

```
public void Serialize()
{
    var reqif = new ReqIF();
    this.reqIF.Lang = "en";

    var header = new ReqIFHeader()
    {
        Comment = "this is a comment",
        CreationTime = DateTime.Parse("2015-12-01"),
        Identifier = "reqifheader",
        RepositoryId = "a repos id",
        ReqIFToolId = "reqifsharp",
        ReqIFVersion = "1.0",
        SourceToolId = "reqifsharp",
        Title = "this is a title"
    };

    this.reqIF.TheHeader.Add(header);

    var reqIfContent = new ReqIFContent();
    this.reqIF.CoreContent.Add(reqIfContent);

    var resultFileUri = "some-file-path.reqif";
    var serializer = new ReqIFSerializer(false);
    serializer.Serialize(this.reqIF, resultFileUri , null);
}
```