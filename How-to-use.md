How to use the non-GPL artifact.

## pom.xml

After build and install the artifact, you can add following dependencies to your pom.xml to use it.

```
    <properties>
        <javacpp.version>4.3.1-1.5.5-SNAPSHOT</javacpp.version>
    </properties>

    <!-- This is needed to use SNAPSHOT artifact -->
    <dependencies>
        <dependency>
            <groupId>org.bytedeco</groupId>
            <artifactId>ffmpeg</artifactId>
            <version>${javacpp.version}</version>
        </dependency>
        <dependency>
            <groupId>org.bytedeco</groupId>
            <artifactId>ffmpeg</artifactId>
            <version>${javacpp.version}</version>
            <classifier>linux-x86_64</classifier>
        </dependency>
    </dependencies>
```

Default artifact is non-GPL version.

If you want to use GPL version, set classifier to "linux-x86_64-gpl".

## Use forked version from maven central

If you want to use our "forked" version published on maven central,
replace the groupId with 'com.github.javacpp-nogpl'.

```
    <properties>
        <javacpp.version>4.3.1-1.5.4</javacpp.version>
        <!-- <javacpp.version>4.3.1-1.5.5-SNAPSHOT</javacpp.version> -->
    </properties>

    <!-- If you want to use SNAPSHOT version, you need this repository settings. -->
    <!--
    <repositories>
        <repository>
            <id>snapshots-repo</id>
            <url>https://oss.sonatype.org/content/repositories/snapshots</url>
            <releases><enabled>false</enabled></releases>
            <snapshots><enabled>true</enabled></snapshots>
        </repository>
    </repositories>
    -->

    <dependencies>
        <dependency>
            <groupId>com.github.javacpp-nogpl</groupId>
            <artifactId>ffmpeg</artifactId>
            <version>${javacpp.version}</version>
        </dependency>
        <dependency>
            <groupId>com.github.javacpp-nogpl</groupId>
            <artifactId>ffmpeg</artifactId>
            <version>${javacpp.version}</version>
            <classifier>linux-x86_64</classifier>
        </dependency>
    </dependencies>
```


