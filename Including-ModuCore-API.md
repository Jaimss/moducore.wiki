[![Stable Release](https://img.shields.io/github/v/release/jaimss/jcore?color=brightgreen&label=stable)](https://github.com/Jaimss/jcore/releases) 
[![Latest Release](https://img.shields.io/github/v/release/jaimss/jcore?color=ffaa00&include_prereleases&label=snapshot)](https://github.com/Jaimss/jcore/releases)

Page Updated `v0.0.1`.
## How to Include ModuCore API
Adding ModuCore into your project is incredibly easy using maven/gradle. For gradle instructions, click [here](#gradle). For maven, click [here](#maven).
 
**IMPORTANT:** Replace `{version}` below with the latest version, found at the top of the page. If you are using a snapshot, use the version labeled snapshot. If the two versions are the same, use the stable version along with the releases repository.

### Gradle
First, you need to add the repository. The public repository pulls both snapshots and releases.
```groovy
repository {
    //...
    maven { url 'https://repo.jaims.dev/repository/maven-public/' }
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
  <url>https://repo.jaims.dev/repository/maven-public/</url>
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