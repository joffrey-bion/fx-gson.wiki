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

And a few `InstanceCreator`s to handle observable collections:

- `ObservableList`
- `ObservableMap`
- `ObservableSet`

### Deserialization

The deserialization of the properties' values is done by creating a "Simple" property of the relevant type. For instance, the integer 5 will be deserialized as a `new SimpleIntegerProperty(5)`.

Observable collections are deserialized using the more standard implementation:
- `ObservableList` is deserialized as `FXCollections.observableArrayList()`
- `ObservableMap` is deserialized as `FXCollections.observableHashMap()`
- `ObservableSet` is deserialized as `FXCollections.observableSet()` (internally uses a `HashSet`)

#### Implementation override

If you use a different implementation for your observable collections of a particular type (say, ObservableList), then, in order for FX Gson to use your own implementation, you need to register your own `Serializer` or `TypeAdapter` to this GsonBuilder:

    GsonBuilder builder = FxGson.coreBuilder().registerTypeAdapter(ObservableList.class, new MyCollectionTypeAdapter());

Note that this will affect all `ObservableList`s. If you only want to override the implementation of the observable collection contained in a particular class `MyClass`, then you need to [specify your own `Serializer` or `TypeAdapter`](https://github.com/google/gson/blob/master/UserGuide.md#custom-serialization-and-deserialization) for that class instead of the collection class itself:

    GsonBuilder builder = FxGson.coreBuilder().registerTypeAdapter(MyClass.class, new MyClassTypeAdapter());

Where `MyClassTypeAdapter` handles the deserialization of the field of the collection class you want.

## Full builder

This GsonBuilder is pre-setup with the same factory as the core builder, plus an extra `TypeAdapterFactory` able to handle the following types:

- `javafx.scene.paint.Color`
- `javafx.scene.text.Font`

The `Color` class is serialized as its RGBA hexadecimal representation preceded by #. For instance, `Color.RED` is serialized as `#ff0000ff`.

The `Font` class is serialized as the string `"Family,Weight,Size"`. For instance, the standard Arial font in 12pt is serialized as `"Arial,Regular,11.0"`, and the Sans Serif font in 14pt bold gives `"SansSerif,Bold,14.0"`.