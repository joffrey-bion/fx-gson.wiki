#### Manually
 
You may directly download the JAR from 
[FX Gson's Bintray Repository](https://bintray.com/joffrey-bion/maven/fx-gson/_latestVersion), although I recommend
using a build tool such as [Gradle](https://gradle.org/).
 
#### In Gradle

```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'org.hildan.fxgson:fx-gson:2.0.1'
}
```

#### In Maven

I personally recommend using Gradle, but if you must:

```xml
    <dependency>
      <groupId>org.hildan.fxgson</groupId>
      <artifactId>fx-gson</artifactId>
      <version>2.0.1</version>
      <type>pom</type>
    </dependency>
```    

Note: the artifact is in the Bintray JCenter repository, not in Maven Central, so make sure you point your maven to JCenter by adding it to your `settings.xml` using the URL `http://jcenter.bintray.com`.

Here is what it looks like, for convenience:

    <?xml version="1.0" encoding="UTF-8" ?>
    <settings xsi:schemaLocation='http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd'
              xmlns='http://maven.apache.org/SETTINGS/1.0.0' xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'>

        <profiles>
            <profile>
                <repositories>
                    <repository>
                        <snapshots>
                            <enabled>false</enabled>
                        </snapshots>
                        <id>central</id>
                        <name>bintray</name>
                        <url>http://jcenter.bintray.com</url>
                    </repository>
                </repositories>
                <pluginRepositories>
                    <pluginRepository>
                        <snapshots>
                            <enabled>false</enabled>
                        </snapshots>
                        <id>central</id>
                        <name>bintray-plugins</name>
                        <url>http://jcenter.bintray.com</url>
                    </pluginRepository>
                </pluginRepositories>
                <id>bintray</id>
            </profile>
        </profiles>
        <activeProfiles>
            <activeProfile>bintray</activeProfile>
        </activeProfiles>
    </settings>

You may probably find a more up-to-date XML example by clicking on the "Set me up!" blue rectangle on the 
[JCenter home page](https://bintray.com/bintray/jcenter).