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

This GsonBuilder is pre-setup with the same factory as the core builder, plus an extra `TypeAdapterFactory` able to handle the following types:

- `javafx.scene.paint.Color`
- `javafx.scene.text.Font`

The `Color` class is serialized as its RGBA hexadecimal representation preceded by #. For instance, `Color.RED` is serialized as `#ff0000ff`.

The `Font` class is serialized as the string `"Family,Weight,Size"`. For instance, the standard Arial font in 12pt is serialized as `"Arial,Regular,11.0"`, and the Sans Serif font in 14pt bold gives `"SansSerif,Bold,14.0"`.