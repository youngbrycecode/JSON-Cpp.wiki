# JsonFile loading

The most abstract construct in this library is the JsonFile object. The purpose of this file is to make it quick and easy to load Json data from a file
directly into a usable Json format!

Fortunately, it's really easy to use this construct. Use the following code to create your first JsonFile.

```
JsonFile file("jsonfile.json");
```

Assuming no errors occurred in the json parser, all the data from the json file is stored inside the class in a tree-like structure.
In order to use and modify the data, use `JsonValue* values = file.getHead();`

See [JsonValue](https://github.com/youngbrycecode/JSON-Cpp/wiki/JsonValue) wiki!

After loading and modifying the data, the Json file can be saved to the file system with `file.save("filename", false);`
The boolean value indicates whether it should beautify the json so the file is easier to read.