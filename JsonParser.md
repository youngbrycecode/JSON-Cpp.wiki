# JsonParser

You will likely not have to use this class very much because most of the features are handled in the class itself without an exposed interface.
The parser's sole responsibility is to read a Json string and convert it into the Json structure given by [JsonValue](https://github.com/youngbrycecode/JSON-Cpp/wiki/JsonValue)

To use the class, first create a new Json object with the string you intend to parse.
```
char jsonString[] = "{\"test\":[1,2,3]}";
JsonParser parser(jsonString, sizeof(jsonString) / sizeof(jsonString[0]));
```
Note! The input needs to be a char*, not a string, or a const char* because of the way the lexer works. The [JsonFile](https://github.com/youngbrycecode/JSON-Cpp/wiki/JsonFile) object will handle this if loading from a file.

To parse the Json into a usable format use the following call.
```
JsonValue jsonStructure;
parser.parseJson(&jsonStructure);
```