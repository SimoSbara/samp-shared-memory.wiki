### Open a Shared Memory Segment

`native OpenShMemory(const memName[], memSize)`
> ### Parameters:
> * **memName** is the name of shared memory segment.
> * **memSize** is the size in number of elements of the shared memory segment. **NOTE: the conversion to bytes is done in the plugin.**
> ### Return Value:
> * returns 0 on success.
> * returns 1 on fail with printf in console.

### Destroy a Shared Memory Segment

`native DestroyShMemory(const memName[])`
> ### Parameters:
> * **memName** is the name of shared memory segment.
> ### Return Value:
> * always returns 0.

### Get Data from an existing Shared Memory Segment

`native GetShMemoryData(const memName[], dest[])`
> ### Parameters:
> * **memName** is the name of shared memory segment.
> * **dest** is the data structure where the data is going to be stored. **NOTE: values inside the data structure will be overwritten!**
> ### Return Value:
> * returns 0 on success.
> * returns 1 on fail with automatic destroy of the segment and printf in console of the error.
> * returns 2 on collision with another process reading/writing.

### Set Data on an existing Shared Memory Segment

`native SetShMemoryData(const memName[], input[], copySize, startOffset = 0)`
> ### Parameters:
> * **memName** is the name of shared memory segment.
> * **input** is the data structure with the data to be stored in the segment.
> * **copySize** is the size of the copy in number of elements. **NOTE: the size must not exceed the shared memory segment size!**
> * **startOffset defaults on 0** is the offset of the copy in number of elements. **NOTE: the size must not exceed the shared memory segment size!**
> ### Return Value:
> * returns 0 on success.
> * returns 1 on fail with automatic destroy of the segment and printf in console of the error.
> * returns 2 on collision with another process reading/writing.

### Get the Size in Bytes of an existing Shared Memory Segment

`native GetShMemorySize(const memName[])`
> ### Parameters:
> * **memName** is the name of shared memory segment.
> ### Return Value:
> * returns -1 on fail.
> * returns the size of the segment in bytes on success.
