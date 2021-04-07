# JsonArray

JsonArray objects are used to store a list of [JsonValues](https://github.com/youngbrycecode/JSON-Cpp/wiki/JsonValue). The term array is a bit of a misnomer because they function more like an std::vector because you can add and remove elements with indices. In fact, the JsonArray is implemented with a vector.

Getting, adding and removing objects is done in the exact same way as with a [JsonObject](https://github.com/youngbrycecode/JSON-Cpp/wiki/JsonObject) with the small difference that the interface has slightly different names. You can still use the [] operator, but the method to get the elements with a function call is `array->get(index);`.