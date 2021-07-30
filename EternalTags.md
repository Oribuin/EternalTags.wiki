# Welcome to the EternalTags wiki
EternalTags is a lightweight customizable tags plugin with SQLite/MySQL Support.

Most plugin information is on the Spigot Page.

This is how to implement EternalTags API into your plugin.

## Gradle
```gradle
repositories {
    maven { url "https://repo.rosewooddev.io/repository/public/" }
}

dependencies {
    compileOnly 'xyz.oribuin:eternaltags:1.0.10'
}
```
## Maven
```pom
<repositories>
    <repository>
        <id>rosewood-repo</id>
        <url>https://repo.rosewooddev.io/repository/public/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>xyz.oribuin</groupId>
        <artifactId>eternaltags</artifactId>
        <version>1.0.10</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```