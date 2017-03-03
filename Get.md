`get` will get the data from JSON cache. If data is not present the it will raise `NotInCacheError`.

Example of getting data from the cache

```python
from jsoncache import JSONCache

cache = JSONCache('cache.json')
cache.put('key', 'value')
v = cache.get('key')  # v -> 'value'
```

### Usage
```python
get(*args)
```

`get` method accepts variable number of arguments. These arguments will represent the nested path inside the JSON object for which value is to be retrieved.

```json
{
    "name": {
        "first": "Arpit"
    }
}
```
`cache.get('name', 'first')` will return 'Arpit'.

### Constraints
 - at least one key should be given as argument to method `get`
 - series of keys provided should all be strings

### Exceptions
While putting record in cache following exceptions might be raised

#### ArgumentError
This error is raised when minimum number of arguments required by `get` are not passed while calling the method.

#### NotInCacheError
This error is raised when the key looked for does not exist in cache.

#### CacheIOError
This error is raised when there is something wrong with reading and writing JSON content.
 - When reading from the cache file is not possible due to some IO error.
 - When cache file is not a valid JSON file. This could happen if someone manually changed the content of the cache file.