# About
The File class is used to save and load files into the byte array.

# Save
To save a stream of data from the `std::vector<std::byte> stream`. You have to call:

```C++
File::save(std::string file, std::vector<std::byte> stream);
```

From all the examples [Fields](https://github.com/nigeldouglass/Serialization/wiki/Field), [Arrays](https://github.com/nigeldouglass/Serialization/wiki/Array), [Objects](https://github.com/nigeldouglass/Serialization/wiki/Object) and [Database](https://github.com/nigeldouglass/Serialization/wiki/Database). We have called the `std::vector<std::byte>` stream.

Now all that needs to be done is call the `File::save()` function and pass in a location/file and the stream.
```C++
File::save("C:\\Users\\NAME\\output.txt", stream);
```

This will then create a file called output.txt and store all the bytes of data we have stored in the stream into the text file.