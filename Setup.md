This is how to get LibGui into your development environment:

1. Add the Cotton repository:

    ```groovy
    repositories {
        maven {
            name = "CottonMC"
            url = "https://server.bbkr.space/artifactory/libs-release"
        }
    }
    ```
   > **Note:** This is not the same `repositories` as the one in `publishing`! You have to add the repository to a top-level `repositories` block.

2. Add the dependency, replacing `<version>` with your desired LibGui version:
    ```groovy
    dependencies {
        modImplementation include("io.github.cottonmc:LibGui:<version>")
    }
    ```
    The `include` makes Loom bundle LibGui within your mod jar.

    Here's the latest version: [![Maven metadata URL](https://img.shields.io/maven-metadata/v/http/server.bbkr.space:8081/artifactory/libs-release/io/github/cottonmc/LibGui/maven-metadata.xml.svg?style=flat-square&color=49bfe0)](http://server.bbkr.space:8081/artifactory/libs-release/io/github/cottonmc/LibGui)