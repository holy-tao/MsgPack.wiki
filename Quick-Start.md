Out of the box, `MsgPack` can serialize and deserialize Maps, Arrays, and Primitives. To deserialize data, simply call `MsgPack.Decode`. `Decode` can accept either a filepath, a [File Object](https://www.autohotkey.com/docs/v2/lib/File.htm) (you must have read permissions), or a [Buffer](https://www.autohotkey.com/docs/v2/lib/Buffer.htm).

```autohotkey
decoded := MsgPack.Decode("path/to/file.messagepack")
decoded := MsgPack.Decode(FileRead("path/to/file.messagepack", "RAW"))
decoded := MsgPack.Decode(FileOpen("path/to/file.messagepack"), "r"))
```

There are two primary encoding entry points. To encode data to a Buffer, use `EncodeToBuffer`. This will create a new `Buffer` and return it.
```autohotkey
encoded := MsgPack.EncodeToBuffer(myObject)
```

To encode data to a File, use `EncodeToFile`. This method takes in an open File Object and writes data directly to it. `EncodeToFile` has no return value
```autohotkey
MsgPack.EncodeToFile(FileOpen("path/to/file.messagepack", "w+"), myObject)
```