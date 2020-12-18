Selene uses a multi-module configuration using [Apache Maven](https://maven.apache.org/) to separate implementations and core definitions. Each module is responsible for one thing, and one thing only. Current modules are:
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
| Install (all)              | `mvn clean install`             |
| Install (excluding Darwin) | `mvn -pl -darwin clean install` |
| Generate JavaDocs          | `mvn javadoc:aggregate`         |
| Test server (Sponge)       | [Development Server - Sponge](https://github.com/GuusLieben/Selene/wiki/Maven#sponge-112) |

## Building
Selene uses Maven to automate builds, performing several steps before and after a build has completed.  
To build, use `mvn clean install` or `mvn -pl -darwin clean install` (if you wish to skip Darwin extensions).

Builds can then be found under `/dist/` in the base directory where you cloned Selene. Builds are
separated into different sub-directories based on the module that has been built. Usually you'll only need platform
specific builds, like Sponge which can be found in `/dist/sponge/`.

Two packaged builds exist for each build, `original` and `shaded`.  

- `original` contains _only_ Selene, and follows the
naming scheme `original-selene-{module}-{version}-{date}_{time}.jar`.  

- `shaded` contains required dependencies which are not already expected to be present on a platform, and follows the 
naming scheme `selene-{module}-{version}-{date}_{time}.jar`. Some dependencies may be excluded from the `shaded` build 
if they are expected to be on the platform, these dependencies differ per platform and are typically excluded in the 
`pom.xml` for the appropriate platform.

## Aggregated documentation
Documentation is typically pre-built in `/docs/` in this repository, and is available at 
[https://guuslieben.github.io/Selene/](https://guuslieben.github.io/Selene/). This contains the aggregated JavaDocs for
all sources within Selene. To generate these JavaDocs yourself, use `mvn javadoc:aggregate`.

## Development Server
Selene contains pre-made servers for its supported platforms, with automatic build distributions towards those platforms. These servers are included in the `servers` submodule. Depending on your Git client these may not be cloned directly, to ensure their availability use `git clone --recurse-submodules https://github.com/GuusLieben/Selene.git`.

To run the server, we recommend using [IntelliJ IDEA](https://www.jetbrains.com/idea/). 

### Sponge 1.12
Create a configuration to activate a JAR Application as follows:
- Go to Run > Edit Configurations
- Add a new configuration (Alt+Insert on Windows)
- Select 'JAR Application'
- For 'Path to JAR' select `${your working directory}\servers\sponge-112\forge-1.12.2-2709.jar`
- For 'VM Options' enter your preferred flags, it is recommended to run the development server with at least 3GB of allocatable memory (`-Xmx3G`)
- For 'Working directory' select `${your working directory}\servers\sponge-112\`
- Leave the JRE and classpath settings as default
- Add Maven Goal `-DskipTests=true clean install` to run 'Before launch'

![image](https://user-images.githubusercontent.com/10957963/101648084-c1913d00-3a39-11eb-9d90-37c8ef7cdd69.png)
