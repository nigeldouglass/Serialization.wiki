# About
A Database is the highest level of data storage.
A Database can hold multiple [Arrays](https://github.com/nigeldouglass/Serialization/wiki/Array), [Fields](https://github.com/nigeldouglass/Serialization/wiki/Field) and [Objects](https://github.com/nigeldouglass/Serialization/wiki/Object).

# Creation
To create a Database you first need to instantiate a Database object. Along with the name you want to store the data to.

```C++
Database* db = Database::Int("ExampleDB");
```

For example. We will be using the [Arrays](https://github.com/nigeldouglass/Serialization/wiki/Array), [Field](https://github.com/nigeldouglass/Serialization/wiki/Field) and [Object](https://github.com/nigeldouglass/Serialization/wiki/Object) example and storing them into the Database.

In the [Object](https://github.com/nigeldouglass/Serialization/wiki/Object) example. We stored prime numbers and an integer in an example Object.
```C++
std::vector<int> primeNumbers { 2, 3, 5, 7, 11 };
Array* a = Array::Int("prime", primeNumbers);
field* f = field::Int("number", 1);
Object* o = Object::Object("Example3");
o->push_field(f); //Push field f into the object
o->push_array(a); //Push array a into the object
```

We are also going to add another field that is a boolean of false.
```C++
field* f2 = field::Boolean("Allow", false);
```

Now we have to push any [arrays](https://github.com/nigeldouglass/Serialization/wiki/Array), [fields](https://github.com/nigeldouglass/Serialization/wiki/Field) and [objects](https://github.com/nigeldouglass/Serialization/wiki/Object) into the database that we would like to store. This is done by using the following functions. 
```C++
Database::push_field(field field);
Database::push_array(Array array);
Database::push_object(Object object);
```

We have already stored `field* f` and `Array* a` in `Object* o`. So we can just push the object straight into the Database.
```C++
db->push_object(o);
```
Then for `field* f2` we can use the `Database::push_field(field field);`
```C++
db->push_field(f2);
```

# Storing Data
To store the data into a byte array. You first need to create a `std::vector` object with type `std::byte`.

```C++
std::vector<std::byte> stream;
```

Once the byte stream has been created. You then just pass the stream vector into the `getBytes()` function.

```C++
db->getBytes(&stream, 0);
```
By calling the above methods. We are storing the Object with name "Example3" into the stream. Along with its children, Array "Prime" of prime numbers and the Field "Number" of 1. As well as the Field "Allow" of false into the Database.