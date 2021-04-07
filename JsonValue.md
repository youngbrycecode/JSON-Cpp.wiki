# JsonValue

Every Json data type is stored within a Json value class in some way. The [JsonParser](https://github.com/youngbrycecode/JSON-Cpp/wiki/JsonParser) object always returns the first object as a JsonValue.

A JsonValue may store one of the following public members:
- `objectValue`: [JsonObject](https://github.com/youngbrycecode/JSON-Cpp/wiki/JsonObject)*
- `arrayValue`: [JsonArray](https://github.com/youngbrycecode/JSON-Cpp/wiki/JsonArray)*
- `stringValue`: std::string
- `numberValue`: int
- `floatValue`: double
- `booleanValue`: bool
- `isNull`: bool
- `type`: JsonValueType

Each of these can be returned with public fields within the structure. If you already know the type a JsonValue is, you can simply request from the JsonValue the correct value member. If you don't know the type, it is stored within the `type` member and you can easily figure out which one it is with a switch or if statement.
