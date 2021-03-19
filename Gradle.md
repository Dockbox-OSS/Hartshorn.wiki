Selene uses a multi-module configuration using [Gradle](https://gradle.org/) to separate implementations and core definitions. Each module is responsible for one thing, and one thing only. Current modules are:
- **Selene Core** (`selene-core`)  
Contains the low-level API for Selene, containing only core necessities to be able to work with Selene.
- **Selene Common** (`selene-common`)  
Contains default and partial implementations of Selene's API which can be used by platform implementations.
- **Modules** (`modules`)  
The base for integrated modules. These are isolated from all platform implementations and only communicate through Selene Core & Common. They typically provide no top-level functionality, and instead offer quicker ways to handle certain actions internally.
  - **Sub projects**  
    All sub-projects of this module represent a unique module. These are isolated from each other, but dynamically included in platform projects
- **Sponge 1.12** (`sponge-1.12`)  
The platform implementation for [Sponge 1.12 API 7](https://github.com/SpongePowered/SpongeForge/).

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
These servers can be generated using the appropriate `downloadDevServer` task for each relevant platform module. 
This automatically downloads the appropriate server files from their respective authors/approved CDNs, see [this PR](https://github.com/GuusLieben/Selene/pull/214) for more details.

To run the server, we recommend using [IntelliJ IDEA](https://www.jetbrains.com/idea/). 
Each relevant platform module will have a `runDevServer` task which prepares and executes the development server for that platform.
The `runDevServer` exposes a debugging socket on port 5005. Using IntelliJ IDEA you can manually attach your debugger once the task starts
(the IDE will notify you of this). To attach automatically, we recommend the use of [AttachMe](https://plugins.jetbrains.com/plugin/13263-attachme).
