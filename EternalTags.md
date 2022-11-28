# Welcome to the EternalTags wiki
EternalTags is a lightweight customizable tags plugin used for RGB Support & SQL Support

Here is how to implement EternalTags API into your plugin

## Gradle Groovy
```gradle
repositories {
    maven { url "https://repo.rosewooddev.io/repository/public/" }
}

dependencies {
    compileOnly 'xyz.oribuin:eternaltags:1.1.6'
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
        <version>1.1.6</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```