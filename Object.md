# About
An Object is the third level of data storage after [Array](https://github.com/nigeldouglass/Serialization/wiki/Array).
An Object can hold multiple [Arrays](https://github.com/nigeldouglass/Serialization/wiki/Array) and [Field](https://github.com/nigeldouglass/Serialization/wiki/Field).

# Creation
To create an Object you first need to instantiate an Object object. Along with the name you want to store the value to.

For example. We will be using the [Arrays](https://github.com/nigeldouglass/Serialization/wiki/Array) and [Field](https://github.com/nigeldouglass/Serialization/wiki/Field) example and storing them into the Object.

```C++
std::vector<int> primeNumbers { 2, 3, 5, 7, 11 };
Array* a = Array::Int("prime", primeNumbers);
field* f = field::Int("number", 1);
```

```C++
Object* o = Object::Object("Example3");
```

Now we have to push the [array](https://github.com/nigeldouglass/Serialization/wiki/Array) and [field](https://github.com/nigeldouglass/Serialization/wiki/Field) into the object. This is done by using the following functions. 
```C++
Object::push_field(field field);
Object::push_array(Array array);
```

```C++
o->push_field(f); //Push field f into the object
o->push_array(a); //Push array a into the object
```

# Storing Data
To store the data into a byte array. You first need to create a `std::vector` object with type `std::byte`.

```C++
std::vector<std::byte> stream;
```

Once the byte stream has been created. You then just pass the stream vector into the `getBytes()` function.

```C++
o->getBytes(&stream, 0);
```
By calling the above methods. We are storing the Object with name "Example3" into the stream. Along with its children, Array "Prime" of prime numbers and the Field "Number" of 1.