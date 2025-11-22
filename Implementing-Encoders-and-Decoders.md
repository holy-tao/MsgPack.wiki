You can define up to custom encoders and decoders for objects. These types use the [extension type](https://github.com/msgpack/msgpack/blob/master/spec.md#extension-types) format, and you can define up to 128 of the per application. You should familiarize yourself with the [messagepack specification](https://github.com/msgpack/msgpack/blob/master/spec.md) before starting development on extension types. 

MsgPack defines extension types on a per-class basis. When encoding values, if the value is an object, MsgPack will check each registered extension type using [`is`](https://www.autohotkey.com/docs/v2/Variables.htm#is). To allow a type to be encoded this way, you must implement an Encoder, which is an instance method, and a static Decoder.

### Implementing Encoders
An object is encodable if it has a `MsgPackEncode` method that takes one parameter. When MsgPack encounters such an object, it calls `MsgPackEncode` and passes in a [`BinaryWriter`](https://github.com/holy-tao/MsgPack/blob/main/utils/BinaryWriter.ahk) object. The object being encoded must then encode itself using the writer.

> [!IMPORTANT]
> A `MsgPackEncode` implementation must write the type code and buffer size as well as the object's serialized data. Type code and size must be [big-endian](https://en.wikipedia.org/wiki/Endianness) - encoders can use the [`BEWriter`](https://github.com/holy-tao/MsgPack/blob/main/utils/BEWriter.ahk) class utilities to accomplish this. While not required for extension types, MessagePack data is generally all big endian.

For example, an object that holds three Integers may choose to encode them in order, after writing the size and type code. Because we know that we will only require 12 bytes, we can use the [fixext16](https://github.com/msgpack/msgpack/blob/master/spec.md#ext-format-family) length identifier. We must also choose a type identifier, which must be a non-negative integer between 0 and 127. In the example below, we use 2. Note that the type identifier is always encoded as an 8-bit signed Integer.

```autohotkey
class Box {
    width := 0
    height := 0
    depth := 0

    MsgPackEncode(writer) {
        writer.WriteByte(MsgPackType.fixext16)    ; Format and length are both indicated here
        BEWriter.WriteInt8(writer, 2)             ; BEWriter will reverse the bytes for us

        BEWriter.WriteInt32(writer, this.width)
        BEWriter.WriteInt32(writer, this.height)
        BEWriter.WriteInt32(writer, this.depth)
        BEWriter.WriteInt32(writer, 0)            ; We must fill all 16 bytes we reserved by using the fixext16 format identifier
    }
}
```

Your object is now encodable! It's actually not strictly necessary to even define a decoder, though your encoded data won't be terribly useful without one. You can now simply pass instances of the object or collections containing it into the `MsgPack.Encode*` methods, no work required.

### Implementing Decoders
Decoders are static class methods that take a [`BinaryReader`](https://github.com/holy-tao/MsgPack/blob/main/utils/BinaryReader.ahk) object and the `length` (in bytes) of the blob to decode, and returns an instance of the class constructed from the decoded data. The decoder is responsible for consuming the ***entire blob***. Note that when the decoder is called, the format identifier, length, and type code have already been consumed; this is necessary to know which decoding method to call.

For example, to decode our example `Box` object, we might implement a method like this. Note that because we encoded the data in big-endian format, we must decode it using a big-endian reader. The [`BEReader`](https://github.com/holy-tao/MsgPack/blob/main/utils/BEReader.ahk) utility class is provided for this purpose.
```autohotkey
class Box {
    <...>

    static MsgPackDecode(reader, length) {
        newBox := Box()

        ; Note we don't need to (in fact, cannot) read in the format identifier, type code, or length
        newBox.width := BEReader.ReadInt32(reader)
        newBox.height := BEReader.ReadInt32(reader)
        newBox.depth := BEReader.ReadInt32(reader)
        
        BEReader.ReadInt32(reader) ; We must consume all 16 bytes of the format, even though the last one isn't meaningful

        return newBox
    }
}
```

#### Registering Types
Before decoding data using a custom format, we must first make `MsgPack` aware of its existence (this is not necessary when *encoding* data because we have more type information available and can infer encodability). This is done by adding the class to `MsgPack`'s `ExtensionTypes` map. This is a map if Integer type codes to class objects (*not* class instances):

```autohotkey
MsgPack.ExtensionTypes[2] := Box
```

Now we can freely decode data containing `Box` objects. Note that if you try to decode an extension type that has not been registered, `MsgPack` throws a [`TypeError`](https://www.autohotkey.com/docs/v2/lib/Error.htm#TypeError).