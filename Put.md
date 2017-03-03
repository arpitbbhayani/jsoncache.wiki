`put` will put data into JSON cache. Depending on the `autosave` option providing during initialisation of JSONCache the contents will be saved or not in the cache file.

Example of putting data in cache

```python
from jsoncache import JSONCache

cache = JSONCache('cache.json')
cache.put('key', 'value')
```

### Usage
```python
put(*args)
```

`put` method accepts variable number of arguments. These arguments will represent the nested path inside the JSON object.

`cache.put('name', 'first', 'Arpit')` will result into JSON looking something like this

```json
{
    "name": {
        "first": "Arpit"
    }
}
```

### Constraints
 - at least one key and one value should be given as argument to method `put`
 - value to be stored should be of valid JSON datatype
 - series of keys provided should all be strings

### Exceptions
While putting record in cache following exceptions might be raised

#### ArgumentError
This error is raised when minimum number of arguments required by `put` are not passed while calling the method.

#### CacheIOError
This error is raised when there is something wrong with reading and writing JSON content.
 - When reading from the cache file is not possible due to some IO error
 - When cache file is not a valid JSON file. This will happen if someone manually changed the content of the cache file.

#### CacheUpdateError
This error is raised when there is something wrong during updating the cache. Some common scenarios are:
 - The series of keys given to the `put` method are not string
```python
cache.put('key1', 1, 'value')
```
 - The path provided in `put` already exists it is invalid to update such path.
```python
{
    "key1": {
        "key2": [1, 2, 3]
    }
}

cache.put('key1', 'key2', 'key3', 'key4', 'value')
```
 - The value to be stored is not a valid JSON data type.