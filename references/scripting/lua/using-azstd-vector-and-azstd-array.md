# Using AZStd::vector and AZStd::array: Using AZStd::vector and AZStd::array

<a id="source-using-azstdvector-and-azstdarray"></a>

In Lua, vectors and arrays act much like tables, aside from a couple of restrictions. Both vector and array share the capabilities below.

**Length Operator `#`**
Prefix a collection's name with the length operator `#` to read how many elements it holds, as shown next.

```
#myCollection
```

**Indexing \[\]**
Reach the items in a collection through square-bracket indexing, per the syntax below. As with Lua tables, indexing starts at 1.

```
myCollection[index]
```

`Vector` additionally exposes these methods for changing the collection.

**push\_back**
Append an element to the vector with the `push_back` method, as the example below shows.

```
myCollection:push_back(5)
```

**pop\_back**
Drop the vector's final element with the `pop_back` method, as the example below shows.

```
myCollection:pop_back()
```

**clear**
Empty the vector entirely with the `clear` method, as the example below shows.

```
myCollection:clear()
```
