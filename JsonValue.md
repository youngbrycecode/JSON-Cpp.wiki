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

The JsonValue has a separate constructor for each different type it may store as well as an overloaded updateValue function that works the exact same way as the constructors.

Example code:

```
//sets the first element in the array to integer value 10
JsonValue* value = jsonFile.getHead();
value->arrayValue->get(0)->updateValue(10);

//create a brand new json value with an integer of 10
JsonValue value(10);

//update the value to something new
value.updateValue("New string value!");

//print it to the screen
std::cout << value.stringValue << "\n";
```
