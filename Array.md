# About
An Array is the second level of data storage after [Field](https://github.com/nigeldouglass/Serialization/wiki/Field) and contains an array of [types](https://github.com/nigeldouglass/Serialization/wiki/Types).
The only difference between this and a Field, is that this object can hold an array of [types](https://github.com/nigeldouglass/Serialization/wiki/Types).

# Creation
To create an array you first need to instantiate an array object with the appropriate data type. Along with the name you want to store the value to and the values you would like to store.

For example. Store an array of prime numbers into an Example Array.

```C++
std::vector<int> primeNumbers { 2, 3, 5, 7, 11 };
Array* a = Array::Int("Example", primeNumbers);
```

# Storing Data
To store the data into a byte array. You first need to create a `std::vector` object with type `std::byte`.

```C++
std::vector<std::byte> stream;
```

Once the byte stream has been created. You then just pass the stream vector into the `getBytes()` function.

```C++
a->getBytes(&stream, 0);
```
By calling the above methods. We are storing the array with name "Example" and value primeNumbers into the stream,.