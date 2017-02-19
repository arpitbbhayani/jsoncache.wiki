```python
>>> from jsoncache import JSONCache
>>> j = JSONCache('cache.json')
>>> j.put('name', 'firstname', 'Arpit')
>>> j.get('name', 'firstname')
'Arpit'
```

To initialize a JSONCache you should pass filepath as the argument. This will
return you an instance of `JSONCache`. This file is where all your cache
content will be stored, fetched and modified.

`.put(*args)` and `.get(*args)` are two methods exposed in JSONCache object
which are used to put something into cache and get something from the cache.
The last argument passed in `put` method should be the value (object) to be
stored in cache and this object should be JSON serializable.

If something is not cache and you are trying to fetch it,
`NotInCacheError` error is raised.

More info about [get](Get), [put](Put), [delete](Delete) and [errors](Errors) can be found in
documentation [here](../../wiki).