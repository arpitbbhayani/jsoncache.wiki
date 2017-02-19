### Lock support

Currently multiple processes should not edit JSONCache at once. This can make cache to go in inconsistent state. So we require a lock system so that when one process is editing the cache, other processes wanted to edit the cache will wait until the first process has released the lock.