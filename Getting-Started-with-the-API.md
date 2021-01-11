Page Updated `v0.0.1`.
## Getting started with ModuCore API
The API is really easy to learn, so I am first going to explain the general layout of everything.

The API is laid out as follows:
- API
  - Manager
    - `method()`

In practice, this would look something like this:
- `ModuCoreAPI`
  - `PlayerManager`
    - `getName(UUID)`

you would then do `moduCoreApi.playerManager.getName(uuid)`.

## Getting an Instance
Now that you know how the API is laid out, you need to get an instance of the API. You can do this with `ModuCoreAPI#instance`, which will return an instance of the API.

## Next Steps
From here, you are all set to start using the API. The next place you should go is the documentation found at [docs.jaims.dev](https://docs.jaims.dev/p/moducore). If you have any questions, please join the discord below!