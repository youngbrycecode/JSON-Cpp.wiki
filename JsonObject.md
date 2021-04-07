# JsonObject

This is a simple json data structure which maps a string for a name to a [JsonValue](https://github.com/youngbrycecode/JSON-Cpp/wiki/JsonValue). There are two different ways to get data from a JsonObject

```
JsonValue* value1 = jsonValue->objectValue->lookupNode("nodeName");
JsonValue* value2 = *(jsonValue->objectValue)["nodeName2"];
```

Both ways are correct, but one uses operator overloading. They both do the exact same thing.

To add elements to the JsonObject, use `jsonObject->addValue("nodeName", newJsonValue);` Please note that the add value function transfers ownership of `newJsonValue` to the JsonObject class which will have the sole responsibility to free the memory. Please dynamically allocate the [JsonValue](https://github.com/youngbrycecode/JSON-Cpp/wiki/JsonValue) you supply.

Example code:

```
JsonValue* str1 = new JsonValue("string!");
JsonObject* object = jsonFile.getHead();
object->addValue("newString!", str1);
```