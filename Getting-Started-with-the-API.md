## Getting started with JCore API
The API is really easy to learn, so I am first going to explain the general layout of everything.

The API is laid out as follows:
- API
  - Manager
    - `method()`
In practice, this would look something like this:
- `JCoreAPI`
  - `PlayerManager`
    - `getName(UUID)`

you would then do `jcoreApi.playerManager.getName(uuid)`.

## Getting an Instance
Now that you know how the API is laid out, you need to get an instance of the API. You can do this with `JCoreAPI#instance`, which will return an instance of the API.