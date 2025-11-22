## Basic Encoding and Decoding

To deserialize data, simply call `MsgPack.Decode`. `Decode` can accept either a filepath, a [File Object](https://www.autohotkey.com/docs/v2/lib/File.htm) (you must have read permissions), or a [Buffer](https://www.autohotkey.com/docs/v2/lib/Buffer.htm).

```autohotkey
decoded := MsgPack.Decode("path/to/file.messagepack")
decoded := MsgPack.Decode(FileRead("path/to/file.messagepack", "RAW"))
decoded := MsgPack.Decode(FileOpen("path/to/file.messagepack"), "r"))
```

There are two primary encoding entry points. To encode data to a Buffer, use `EncodeToBuffer`. This will create a new `Buffer` and return it.
```autohotkey
encoded := MsgPack.EncodeToBuffer(myObject)
```

To encode data to a File, use `EncodeToFile`. This method takes in a filepath or an open File Object and writes data directly to it. If passed a filepath, `MsgPack` will create the file at that path, overwriting any existing files silently. `EncodeToFile` has no return value
```autohotkey
MsgPack.EncodeToFile(FileOpen("path/to/file.messagepack", "w+"), myObject)
MsgPack.EncodeToFile("path/to/file.messagepack", myObject)
```

### Encodable Types
Out of the box, `MsgPack` can serialize and deserialize the following types:
* [Arrays](https://www.autohotkey.com/docs/v2/lib/Array.htm) (All values must themselves be serializable)
* [Maps](https://www.autohotkey.com/docs/v2/lib/Map.htm) (All keys and values must be serializable)
* [Buffers](https://www.autohotkey.com/docs/v2/lib/Buffer.htm)
* [Primitives](https://www.autohotkey.com/docs/v2/Objects.htm#primitive):
  * Numbers
    * Floats
    * Integers
  * Strings
* Specification-defined [extension types](https://github.com/msgpack/msgpack/blob/master/spec.md#extension-types):
  * [Timestamps](https://github.com/holy-tao/MsgPack/blob/main/extensiontypes/MsgPackTimestamp.ahk)

#### Boolean and Nil Values

The MessagePack specification also includes boolean values and `nil`. By default, boolean values are decoded as Integers (`false` = 0, `true` = 1), and `nil` is decoded as an empty string. There are two options available as static `MsgPack` properties to control this behavior:

| Switch                | Default | Description                                                                                                                                                                                                                                   |
|-----------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `MsgPack.NativeBools` | `true`  | If true, MessagePack boolean values are decoded into native AutoHotkey types; that is, Integers. `true` is decoded as 1, `false` is decoded as 0. If false, MessagePack booleans are decoded into `MsgPack.True` and `MsgPack.False` objects. |
| `MsgPack.NativeNils`  | `true`  | If true, MessagePack `nil` values are decoded into native AutoHotkey types; that is, empty strings. If false, MessagePack `nil` values are decoded into `MsgPack.Nil` objects                                                                 |

Note that because `nil` and Boolean values do not exist in AutoHotkey, there is no native AHK data type that will be encoded as `nil` or a Boolean value. To explicitly *encode* bools, you must use the `MsgPack.True` and `MsgPack.False` objects. Similarly, you can use the `MsgPack.Nil` type to explicitly encode a nil value. [Unset variables](https://www.autohotkey.com/docs/v2/Concepts.htm#uninitialized-variables), as determined by [`IsSet`](https://www.autohotkey.com/docs/v2/lib/IsSet.htm), are encoded as `nil` - this is primarily to allow sparse arrays to be encoded without issue.

#### Floating-Point Values
By default, all AutoHotkey floats are encoded as 64-bit Doubles. If necessary, you can enable a switch that will tell the encoder to use a heuristic to determine whether or not it its safe to encode a Float as a 32-bit Single. This heuristic is disabled by default. This approach is not perfect and may lead to the loss of some data. To enable 32-bit float encoding, set `MsgPack.CompactFloats` to true.

## Serializing Objects
`MsgPack` comes with an extension format for serializing arbitrary AutoHotkey objects. Note that if you intend to send this data to another program, that program must also implement the same format. Simply #Include [TypedObject.ahk](https://github.com/holy-tao/MsgPack/blob/main/extensiontypes/TypedObject.ahk), and all AutoHotkey objects will become serializable. You can also [implement your own encoders and decoders](https://github.com/holy-tao/MsgPack/wiki/Implementing-Encoders-and-Decoders) for improved performance and space efficiency.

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