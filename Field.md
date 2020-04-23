# About
A Field is the lowest level of data storage and only contains a single [type](https://github.com/nigeldouglass/Serialization/wiki/Types).

# Creation
To create a field you first need to instantiate a field object with the appropriate data type. Along with the name you want to store the value to and the value you would like to store.

For example. Store an integer of 1 into an Example field.

```C++
field* f = field::Int("Example", 1);
```

Store a boolean of true into an Example2 field.

```C++
field* f2 = field::Boolean("Example2", true);
```

# Storing Data
To store the data into a byte array. You first need to create a `std::vector` object with type `std::byte`.

For this example we will call it stream.
```C++
std::vector<std::byte> stream;
```

Once the byte stream has been created. You then just pass the stream vector into the `getBytes()` function.

```C++
f->getBytes(&stream, 0);
f2->getBytes(&stream, 0);
```
By calling the above methods. We are storing the field with name "Example" and value 1 into the stream, along with the second example, "Example2" with value true.