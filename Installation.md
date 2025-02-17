# Installation

Advancium is *not* a Paper plugin, but a Java library that must be included in your plugin jar.
To avoid conflicts with other plugins, you need to shade (relocate) it properly.

## Gradle

If you're using Gradle, you need to create a fat (uber) jar and relocate Advancium using
the [Gradle Shadow Plugin](https://plugins.gradle.org/plugin/com.gradleup.shadow).

### Add the Shadow Plugin

In your `build.gradle`, add:

```gradle
plugins {
    ...
    id 'com.gradleup.shadow' version '<put_latest_version_here>' // Check for latest version
}
```

> [!TIP]
> You can find the latest version [here](https://plugins.gradle.org/plugin/com.gradleup.shadow).

### Add Advancium as a Dependency

```gradle
dependencies {
    ...
    implementation 'cz.jeme:advancium:1.0.1'
}
```

### Shade (relocate) Advancium

To prevent conflicts with other plugins using Advancium, enable relocation:

```gradle
import com.github.jengelman.gradle.plugins.shadow.tasks.ShadowJar

tasks.named('shadowJar', ShadowJar) {
    enableRelocation = true
    relocationPrefix = "your.plugin.package.shaded"
}
```

Replace `your.plugin.package` with a unique package name for your plugin.

### Build your plugin

Run the following command to create the final jar:

```bash
./gradlew shadowJar
```

## Maven

If you're using Maven, you need the [Maven Shade Plugin](https://maven.apache.org/plugins/maven-shade-plugin/) to
package Advancium inside your plugin jar and relocate it.

### Add the Dependency

In your `pom.xml`, add:

```xml

<dependencies>
    ...
    <dependency>
        <groupId>cz.jeme</groupId>
        <artifactId>advancium</artifactId>
        <version>1.0.1</version>
    </dependency>
</dependencies>
```

### Configure the Shade Plugin

```xml

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>put_latest_version_here</version> <!-- Check for latest version -->
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                    <configuration>
                        <relocations>
                            <relocation>
                                <pattern>cz.jeme.advancium</pattern>
                                <shadedPattern>your.plugin.package.shaded.advancium</shadedPattern>
                            </relocation>
                        </relocations>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

Replace `your.plugin.package` with a unique package name for your plugin.

### Build Your Plugin

Run:

```bash
mvn package
```