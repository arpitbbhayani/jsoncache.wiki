`delete` will delete a specific key from JSON cache. Depending on the `autosave` option providing during initialisation of JSONCache the contents will be saved or not in the cache file. If the path provided is invalid, a `NotInCacheError` error is raised.

Example of deleting data from the cache

```python
from jsoncache import JSONCache

cache = JSONCache('cache.json')
cache.put('key', 'value')
cache.delete('key')  # v -> 'value'
```

### Usage
```python
delete(*args)
```

`delete` method accepts variable number of arguments. These arguments will represent the nested path inside the JSON object that is to be deleted.

```json
{
    "name": {
        "first": "Arpit"
    }
}
```
`cache.delete('name', 'first')` will make the JSON like this

```json
{
    "name": {}
}
```

### Constraints
 - at least one key should be given as argument to method `delete`
 - series of keys provided should all be strings

### Exceptions
While putting record in cache following exceptions might be raised

#### ArgumentError
This error is raised when minimum number of arguments required by `delete` are not passed while calling the method.

#### NotInCacheError
This error is raised when the key looked for does not exist in cache.

#### CacheIOError
This error is raised when there is something wrong with reading and writing JSON content.
 - When reading from the cache file is not possible due to some IO error.
 - When cache file is not a valid JSON file. This could happen if someone manually changed the content of the cache file.