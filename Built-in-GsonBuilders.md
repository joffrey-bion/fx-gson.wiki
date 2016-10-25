# Built-in GsonBuilders

There are currently 2 built-in `GsonBuilder`s in FX Gson: the core builder and the full builder.

## Core builder

This GsonBuilder is pre-setup with a `TypeAdapterFactory` able to handle the following types:

- `BooleanProperty`
- `IntegerProperty`
- `LongProperty`
- `FloatProperty`
- `DoubleProperty`
- `StringProperty`
- `ListProperty`
- `SetProperty`
- `MapProperty`
- `Property<T>` (including `ObjectProperty`)

The deserialization of the values is done by creating a "Simple" property of the relevant type. For instance, the integer 5 will be deserialized as a `new SimpleIntegerProperty(1)`.

## Full builder

This GsonBuilder is pre-setup with the same includes the factory of the core builder, plus an extra `TypeAdapterFactory` able to handle the following types:
