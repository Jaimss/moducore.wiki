[![Stable Release](https://img.shields.io/github/v/release/jaimss/jcore?color=brightgreen&label=stable)](https://github.com/Jaimss/jcore/releases) 
[![Latest Release](https://img.shields.io/github/v/release/jaimss/jcore?color=ffaa00&include_prereleases&label=snapshot)](https://github.com/Jaimss/jcore/releases)

Page Updated `v0.4.0`.
## How to Include ModuCore API
Adding ModuCore into your project is incredibly easy using maven/gradle. For gradle instructions, click [here](#gradle). For maven, click [here](#maven).
 
**IMPORTANT:** Replace `{version}` below with the latest version, found at the top of the page. If you are using a snapshot, use the version labeled snapshot. If the two versions are the same, use the stable version along with the releases repository.

**IMPORTANT:** Due to the fact that ModuCore uses PDM to keep the plugin jar size small, neither the api nor the plugin shades dependencies. If you want access to certain classes that dependencies provide like `Hologram`, `MessageComponent`, and others, you should consider using `https://repo.jaims.dev/repository/all` instead of `maven-public` below. `all` proxies both my `maven-public` as well as other repositories that contain the dependencies I use.

### Gradle
First, you need to add the repository. The public repository pulls both snapshots and releases.
```groovy
repository {
    //...
    maven { url 'https://repo.jaims.dev/repository/maven-public/' } // or `all`, see above.
}
```
And then you simply provide the ModuCore API dependency:
```groovy
dependencies {
    //...
    compileOnly "dev.jaims.moducore:api:{version}"
}
```

### Maven
First, you need to add the repository. The public repository will pull both snapshots and releases.
```xml
<repository>
  <id>jaims-public</id>
  <url>https://repo.jaims.dev/repository/maven-public/</url> <!-- or `all`, see above -->
</repository>
```
And then you need to add the ModuCore API dependency:
```xml
<dependency>
    <groupId>dev.jaims.moducore</groupId>
    <artifactId>api</artifactId>
    <version>{version}</version>
    <scope>provided</scope>
</dependency>
```