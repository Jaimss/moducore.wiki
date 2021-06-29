## API vs Plugin Version
The API follows a shorter version than the plugin. The API is only released every `minor` version. This means that while the plugin version is `major.minor.patch`, the API version is `major.minor`.

#### Plugin
Versions for the ModuCore plugin will follow `major.minor.patch`, meaning that major changes happen during the major version, smaller additions will change the minor version, and patches will be increased for small changes or bug fixes.

#### API
Since the API will only be updated during new features, we can safely assume that the API will only be updated during every minor version. A Patch wouldn't modify the actual API itself, only the implementation of it. This means that the API will follow the `major.minor`. 

#### Build Numbers
Each version released will include a build number after the `major.minor.patch`, like `major.minor.patch-b{buildNumber}`. The build number is the [jenkins](https://ci.jaims.dev/job/moducore) build number, and helps us diagnose issues you have with a particular build. It makes it very easy to get the version you are using down to a very specific github commit. 

#### Examples
If the plugin is currently on version `1.8.12`, the API will be on version `1.8`. If the plugin is version `2.1.2-SNAPSHOT`, the API is `2.1-SNAPSHOT`. If the plugin is `7.2.1-beta` the API is `7.2-beta`.