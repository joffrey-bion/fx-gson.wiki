More often than not, the built-in stuff is not what you need. Fortunately, `FxGson` is simply a helper class registering a particular `TypeAdapterFactory` on a `GsonBuilder`. 

If you need more control, you can use directly or even extend the `JavaFxPropertyTypeAdapterFactory` or `JavaFxExtraTypeAdapterFactory` yourself.

Going one step further, you may even restrict your choice to only the `TypeAdapter`s/`InstanceCreator`s you need, by registering them manually on your own `GsonBuilder`:

    GsonBuilder builder = new GsonBuilder();
    builder.registerTypeAdapter(ObservableList.class, new ObservableListCreator());
    builder.registerTypeAdapter(StringProperty.class, new StringPropertyTypeAdapter());

You can find FX Gson's `TypeAdapter`s/`InstanceCreator`s in the packages `org.hildan.fxgson.adapters` and `org.hildan.fxgson.creators`.