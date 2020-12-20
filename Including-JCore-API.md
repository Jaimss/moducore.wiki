[![Stable Release](https://img.shields.io/github/v/release/jaimss/jcore?color=brightgreen&label=stable)](https://github.com/Jaimss/jcore/releases) 
[![Latest Release](https://img.shields.io/github/v/release/jaimss/jcore?color=ffaa00&include_prereleases&label=snapshot)](https://github.com/Jaimss/jcore/releases)

Page Updated `v1.0.1-SNAPSHOT`.
## How to Include JCore API
Adding JCore into your project is incredibly easy using maven/gradle. For gradle instructions, click [here](#gradle). For maven, click [here](#maven).
 
**IMPORTANT:** Replace `{version}` below with the latest version, found at the top of the page. If you are using a snapshot, use the version labeled snapshot. If the two versions are the same, use the stable version along with the releases repository.

### Gradle
First, you need to add the repository:
```groovy
repository {
    //...
    maven { url 'https://repo.jaims.dev/repository/maven-releases/' } // for releases
    maven { url 'https://repo.jaims.dev/repository/maven-snapshots/' } // for versions ending in -SNAPSHOT
}
```
And then you simply provide the JCore API dependency:
```groovy
dependencies {
    //...
    compileOnly "dev.jaims.jcore:api:{version}"
}
```

### Maven
First, you need to add the repository.
```xml
<!-- For releases -->
<repository>
  <id>jaims-releases</id>
  <url>https://repo.jaims.dev/repository/maven-releases/</url>
</repository>
<!-- For Versions ending in -SNAPSHOT -->
<repository>
  <id>jaims-releases</id>
  <url>https://repo.jaims.dev/repository/maven-snapshots/</url>
</repository>
```
And then you need to add the JCore API dependency:
```xml
<dependency>
    <groupId>dev.jaims.jcore</groupId>
    <artifactId>api</artifactId>
    <version>{version}</version>
    <scope>provided</scope>
</dependency>
```