# Maven

Add dependencies to your pom.xml.

```
    <properties>
        <javacpp.version>4.3.1-1.5.5-SNAPSHOT</javacpp.version>
    </properties>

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
            <classifier>linux-x86_64-nogpl</classifier>
        </dependency>
    </dependencies>
```

Keypoint is to use `linux-x86_64-nogpl` classifier.