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

### Serializing Objects
`MsgPack` comes with an extension format for serializing arbitrary AutoHotkey objects. Note that if you intend to send this data to another program, that program must also implement the same format. Simply #Include [TypedObject.ahk](https://github.com/holy-tao/MsgPack/blob/main/extensiontypes/TypedObject.ahk), and all AutoHotkey objects will become serializable. 

```autohotkey
#Include path/to/TypedObject.ahk

exampleObj := {
    firstName: "John",
    lastName: "Doe",
    SSN: 1234567890
}

encoded := MsgPack.EncodeToBuffer(exampleObj)
decoded := MsgPack.Decode(encoded)

MsgBox(Format("{1} {2}: {3}", decoded.firstName, decoded.lastName, decoded.SSN))
```

The object is encoded as a simple map of property names to property values. TypedObject uses type code 127.

> [!TIP]
> Much better performance and space efficiency can be achieved by defining type-specific encoder and decoder methods. The name -> value map approach encodes strings for property names which can be omitted if you know what properties must exist in what order ahead of time.

There are a few caveats to this approach:
* The object must be able to be created with a zero-argument [`Call()`](https://www.autohotkey.com/docs/v2/lib/Object.htm#Call) - that is; `Call` and `__New` (if present) must have no required parameters
* Object properties are serialized if they are either:
    1. Value-only, OR
    2. They have *both* a `Get` and `Set` accessor. Note that getters are called during encoding and setters are called during decoding.
