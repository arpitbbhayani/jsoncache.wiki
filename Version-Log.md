## 0.0.3
 - `save` method added to JSONCache
 - **autosave** feature added. With this turned off all the changes will be made in-memory and will be saved to file when `.save` is called on JSONCache object. And if turned on, every time something changes in JSONCache object with call of `put` and `delete`, the whole JSON object will be dumped to the file.
 - Constructor signature changed from `JSONCache(filepath)` to `JSONCache(filepath=file_path, autosave=False)`

## 0.0.2
 - `get`, `put` and `delete` methods for JSONCache