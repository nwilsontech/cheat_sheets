|  |
| --- |
| **MAVEN**  Quick Reference Cheat Sheet  Build · Test · Deploy · Manage Multi-Module Projects |

|  |
| --- |
| **1 · CORE BUILD LIFECYCLE** |

*Maven phases execute in order — running a later phase automatically runs all prior phases.*

|  |  |
| --- | --- |
| **Phase / Command** | **What It Does** |
| mvn validate | Validates project structure and POM is correct |
| mvn compile | Compiles source code into /target/classes |
| mvn test | Runs unit tests via Surefire plugin |
| mvn package | Packages compiled code into JAR / WAR / EAR |
| mvn verify | Runs integration tests and checks package is valid |
| mvn install | Installs package into local ~/.m2 repository |
| mvn deploy | Copies final package to remote repository |
| mvn clean | Deletes the /target directory |
| mvn clean install | Full clean build — most commonly used combo |

|  |
| --- |
| **2 · MULTI-MODULE BUILDS ( -pl / -am / -amd )** |

|  |  |  |
| --- | --- | --- |
| **Flag** | **Meaning** | **Example** |
| -pl <module> | Build only the listed module(s) | mvn install -pl APP-WAR |
| -pl mod1,mod2 | Build multiple specific modules | mvn install -pl APP-JAR,APP-WAR |
| -pl !<module> | Exclude a module from the build | mvn install -pl !APP-EAR |
| -am | Also build upstream dependencies of -pl targets | mvn install -pl APP-WAR -am |
| -amd | Also build downstream dependents of -pl targets | mvn install -pl APP-JAR -amd |
| --resume-from | Resume a failed build from a specific module | mvn install --resume-from APP-WAR |

|  |
| --- |
| **💡 Pro Tip:** Run mvn install once to populate your local .m2, then iterate with mvn install -pl APP-WAR -DskipTests to speed up your debug cycle. |

|  |
| --- |
| **3 · COMMONLY USED FLAGS** |

|  |  |  |
| --- | --- | --- |
| **Flag** | **Purpose** | **Example** |
| -DskipTests | Skip test compilation and execution | mvn install -DskipTests |
| -Dmaven.test.skip=true | Skip tests entirely (no compile) | mvn package -Dmaven.test.skip=true |
| -T 4 | Parallel build using 4 threads | mvn install -T 4 |
| -T 1C | 1 thread per CPU core | mvn install -T 1C |
| -o | Offline mode — use local .m2 only | mvn install -o |
| -U | Force update of snapshots/dependencies | mvn install -U |
| -P <profile> | Activate a Maven profile | mvn install -P production |
| -D<prop>=<val> | Set a system property | mvn install -Denv=dev |
| -X | Enable debug/verbose output | mvn install -X |
| -q | Quiet mode — errors only | mvn install -q |
| -e | Show full exception stack traces | mvn install -e |
| --fail-at-end (-fae) | Continue build; report failures at end | mvn install -fae |
| --fail-never (-fn) | Never fail the build (ignore errors) | mvn install -fn |
| -N | Non-recursive — root project only | mvn install -N |

|  |
| --- |
| **4 · DEPENDENCY MANAGEMENT** |

|  |  |
| --- | --- |
| mvn dependency:tree | Show full dependency tree |
| mvn dependency:tree -Dincludes=log4j | Filter tree to specific artifact |
| mvn dependency:resolve | Resolve and list all dependencies |
| mvn dependency:analyze | Find unused/undeclared dependencies |
| mvn dependency:purge-local-repository | Delete & re-download all dependencies |
| mvn dependency:copy-dependencies | Copy all deps to target/dependency/ |
| mvn versions:display-dependency-updates | List available version upgrades |
| mvn versions:use-latest-releases | Auto-update to latest releases |

|  |
| --- |
| **5 · TESTING** |

|  |  |
| --- | --- |
| mvn test | Run all unit tests |
| mvn test -Dtest=MyClassTest | Run a specific test class |
| mvn test -Dtest=MyClassTest#myMethod | Run a specific test method |
| mvn test -Dtest=\*ServiceTest | Run tests matching a pattern |
| mvn failsafe:integration-test | Run integration tests only |
| mvn surefire:test -Dsurefire.useFile=false | Print test output to console |
| mvn test -DforkCount=0 | Run tests in same JVM (easier debug) |

|  |
| --- |
| **6 · CLEAN · PACKAGE · RELEASE** |

|  |  |
| --- | --- |
| mvn clean | Delete /target directory |
| mvn clean package | Clean then build the package artifact |
| mvn clean install -DskipTests | Fast full install — skip tests |
| mvn clean install -pl APP-WAR -am | Clean build of module + its deps |
| mvn release:prepare | Tag release version in SCM |
| mvn release:perform | Build and deploy the tagged release |
| mvn release:rollback | Roll back a prepared (not performed) release |
| mvn versions:set -DnewVersion=2.0.0 | Update project version in all POMs |

|  |
| --- |
| **7 · PROJECT INFORMATION & REPORTING** |

|  |  |
| --- | --- |
| mvn help:effective-pom | Show the fully merged effective POM |
| mvn help:effective-settings | Show merged settings.xml |
| mvn help:describe -Dplugin=... | Describe a plugin and its goals |
| mvn help:system | Print system/env properties |
| mvn site | Generate project reports site |
| mvn validate -X | Debug POM loading issues |
| mvn enforcer:display-info | Show environment info used by enforcer |

|  |
| --- |
| **8 · PROFILES** |

|  |  |
| --- | --- |
| mvn install -P prod | Activate profile named 'prod' |
| mvn install -P prod,security | Activate multiple profiles |
| mvn install -P !dev | Deactivate a profile |
| mvn help:active-profiles | List currently active profiles |

**Declare profiles in your POM or settings.xml:**

|  |
| --- |
| <profiles> <profile> <id>prod</id> <activation><activeByDefault>false</activeByDefault></activation> <properties><env>production</env></properties> </profile> </profiles> |

|  |
| --- |
| **9 · MAVEN WRAPPER ( mvnw )** |

|  |  |
| --- | --- |
| ./mvnw install | Run build with project-bundled Maven version |
| mvn wrapper:wrapper | Generate mvnw wrapper for this project |
| mvn wrapper:wrapper -Dmaven=3.9.6 | Generate wrapper for a specific version |

|  |
| --- |
| **10 · COMMON WORKFLOW RECIPES** |

|  |  |
| --- | --- |
| **Scenario** | **Command** |
| **Fast iteration on one module** | mvn install -pl APP-WAR -am -DskipTests |
| **Resume broken multi-module build** | mvn install --resume-from APP-WAR |
| **Debug a dependency conflict** | mvn dependency:tree -Dverbose |
| **Full clean release build** | mvn clean install -P prod |
| **Check for outdated deps** | mvn versions:display-dependency-updates |
| **Force re-download everything** | mvn clean install -U |
| **Parallel build (faster CI)** | mvn clean install -T 1C -DskipTests |
| **Run only integration tests** | mvn verify -DskipUnitTests |

|  |
| --- |
| **Official Docs:** https://maven.apache.org/guides |  **POM Reference:** https://maven.apache.org/pom.html |
