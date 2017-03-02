### Lock support

Currently multiple processes should not edit JSONCache at once. This can make cache to go in inconsistent state. So we require a lock system so that when one process is editing the cache, other processes wanted to edit the cache will wait until the first process has released the lock.

### Pickle Support

We currently store everything in JSON, hence the type of data that we can store is limited to the data-types supported by JSON. There may be the situation where someone might want to store data other than data-types supported by JSON in the cache, serialized into the file. Hence an option should be provided which which user can store data in pickled format also.