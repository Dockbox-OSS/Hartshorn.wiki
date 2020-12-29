Selene uses a multi-module configuration using [Gradle](https://gradle.org/) to separate implementations and core definitions. Each module is responsible for one thing, and one thing only. Current modules are:
- **Selene Core** (`selene-core`)  
Contains the low-level API for Selene, containing only core necessities to be able to work with Selene.
- **Selene Common** (`selene-common`)  
Contains default and partial implementations of Selene's API which can be used by platform implementations.
- **Extensions** (`extensions`)  
The base for integrated extensions. These are isolated from all platform implementations and only communicate through Selene Core & Common. They typically provide no top-level functionality, and instead offer quicker ways to handle certain actions internally.
- **Sponge 1.12** (`sponge-1.12`)  
The platform implementation for [Sponge 1.12 API 7](https://github.com/SpongePowered/SpongeForge/).
- **Darwin** (`darwin`)
Contains extensions specific to Darwin Reforged. These are only accessible to developers of Darwin Reforged.  
_(Want to disable this module? Go to the base `pom.xml` and remove `darwin` from `project.modules`)_

## Prerequisites
- [Java](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html) 8

## Configurations
| Goal                       | Configuration             |
|----------------------------|---------------------------|
| Build (all)                | `gradle build`            |
| Generate JavaDocs          | [`aggregatedJavadocs`](https://github.com/GuusLieben/Selene/wiki/Gradle#aggregated-documentation) |
| Test server                | [`runDevServer`](https://github.com/GuusLieben/Selene/wiki/Gradle#development-server) |

## Building
Selene uses Gradle **6.x** to automate builds, performing several steps before and after a build has completed.  
__Note:__ If you do not have [Gradle] installed then use ./gradlew for Unix systems or Git Bash and gradlew.bat for Windows systems in place of any 'gradle' command.  
Use `gradle build` to build all Selene modules, build artifacts can then be found under `/dist/` in the base directory 
where you cloned Selene. Builds are versioned by date and by commit hash, with the artifact following the format `$archivesBaseName-$commitHash-$date.jar`.

## Aggregated documentation
Documentation is typically pre-built in `/docs/` in this repository, and is available at 
[https://guuslieben.github.io/Selene/](https://guuslieben.github.io/Selene/). This contains the aggregated JavaDocs for
all sources within Selene. To generate these JavaDocs yourself, use `gradle aggregatedJavadocs`.

## Development Server
Selene contains pre-made servers for its supported platforms, with automatic build distributions towards those platforms. 
These servers are included in the `servers` submodule. Depending on your Git client these may not be cloned directly, to ensure their availability use `git clone --recurse-submodules https://github.com/GuusLieben/Selene.git`.

To run the server, we recommend using [IntelliJ IDEA](https://www.jetbrains.com/idea/). 
Each relevant platform module will have a `runDevServer` task which prepares and executes the development server for that platform.
