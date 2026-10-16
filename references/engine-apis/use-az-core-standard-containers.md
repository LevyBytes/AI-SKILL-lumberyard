# Use AzCore Standard Containers: Use AzCore Standard Containers

<a id="source-use-azcore-standard-containers"></a> <a id="source-use-azcore-standard-containers-1"></a>

**Recommended**: Rather than rolling your own containers, draw on the complete set of AzCore standard containers that Lumberyard ships. Since these containers come with AZ memory allocators already wired in, they cooperate with the AZ memory manager with no extra setup. The set covers the following:

```
array
bitset
deque
fix_unordered_set
fixed_forward_list
fixed_unordered_map
fixed_vector
fixed_list
forward_list
list
map
multimap
multiset
queue
ring_buffer
set
stack
unordered_map
unordered_multimap
unordered_multiset
vector
```

When you work across threads, Lumberyard ships concurrent flavors of `vector`, `map`, `set`, and `fixed`. To browse the source, see `lumberyard_version\dev\Code\Framework\AzCore\AzCore\std\containers`.

**Recommended**: Build your containers by value. Because no `AZStd` container reserves memory while it sits empty, putting one on the heap with `new` is rarely worth doing.

**Recommended**: Hold a container's contents by value. When the container owns contents that were dynamically allocated, keep those contents inside `AZStd` smart pointers.
