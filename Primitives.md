# Primitives
- [Primitive Types](#primitive-types)
- [Primitive Operations](#primitive-operations)

## Primitive Types
Primitive types cannot be constructed with data constructors like normal algebraic data types. They should be either constructed by appending a `#` at the end of a literal, or through primitive operations (or primops).

| Primitive Type | Java Type | Notes |
| :---: | :---: | --- |
| `Char#` | int | |
| `Int#` | int | |
| `Int32#` | int | |
| `Int64#` | long | |
| `Word#` | int | |
| `Word32#` | int | |
| `Word64#` | long | |
| `Float#` | float | |
| `Double#` | double | |
| `JChar#` | char | |
| `JBool#` | boolean | |
| `JByte#` | byte | |
| `JShort#` | short | |
| `Object# c` | Depends on the tag of c |  |
| `JArray# c` | Depends on the tag of c | You *cannot* use `JArray# c` directly! It must be used in conjunction with `Object#`, like `Object# (JArray# Int#)` which corresponds to `int[]` or `Object# (JArray# (Object# String))` which corresponds to `String[]`. |
| `Addr#` | java.nio.ByteBuffer | |
| ``State# a`` | none | |
| `Void#` | none | |
| `Proxy#` | none | |
| ``a ~# b`` | none | |
| ``a ~R# b`` | none | |
| `RealWorld` | ghcvm.runtime.stg.StgClosure | |
| `Array#` | ghcvm.runtime.stg.StgClosure | |
| `ByteArray#` | ghcvm.runtime.stg.StgClosure | |
| `ArrayArray#` | ghcvm.runtime.stg.StgClosure | |
| `SmallArray#` | ghcvm.runtime.stg.StgClosure | |
| `MutableArray#` | ghcvm.runtime.stg.StgClosure | |
| `MutableByteArray#` | ghcvm.runtime.stg.StgClosure | |
| `MutableArrayArray#` | ghcvm.runtime.stg.StgClosure | |
| `SmallMutableArray#` | ghcvm.runtime.stg.StgClosure | |
| `MutVar#` | ghcvm.runtime.stg.StgClosure | |
| `MVar#` | ghcvm.runtime.stg.StgClosure | |
| `TVar#` | ghcvm.runtime.stg.StgClosure | |
| `StablePtr#` | int | |
| `StableName#` | int | |
| `BCO#` | ghcvm.runtime.stg.StgClosure | |
| `Weak#` | ghcvm.runtime.stg.StgClosure | |
| `ThreadId#` | ghcvm.runtime.stg.StgClosure | |

## Primitive Operations (Primops)
TODO: Add all the primitive operations
