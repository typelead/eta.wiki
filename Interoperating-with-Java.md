The Foreign Function Interface (FFI) is the component of GHCVM that deals with importing Java functions into Haskell.

## Importing instance methods
```haskell
-- The declaration for the Object tag type - this is how we tell GHCVM what class this type belongs to.
data {-# CLASS "java.lang.Object" #-} Object = Object (Object# Object)

foreign import java unsafe "java.lang.Object.toString" toString1 :: (Extends a Object) => a -> String
foreign import java unsafe "java.lang.Object.toString" toString2 :: (Extends a Object) => a -> IO JString
foreign import java unsafe "toString" toString3 :: (Extends a Object) => Java a String
```

TODO: Incomplete.