
## Including the core as a Java dependency
You can include the last release of the Moonlight core as a dependency by:
 - [Authenticating to Github Packages](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-gradle-registry#authenticating-to-github-packages)
 - Adding in your `gradle.properties` file (replacing `USERNAME` with your GitHub username, and `TOKEN` with your personal access token) the following:
```
gpr.user=USERNAME
gpr.key=TOKEN
```
 - Including the following code in `build.gradle.kts` (Kotlin script):
```kt
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/MoonlightSuite/Moonlight")
        credentials {
            username = project.findProperty("gpr.user") as String? ?: System.getenv("USERNAME")
            password = project.findProperty("gpr.key") as String? ?: System.getenv("TOKEN")
        }
    }
}

dependencies {
    implementation("eu.quanticol.moonlight:core:1.0-SNAPSHOT")
}
```
More on Github Packages [here](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-gradle-registry#using-a-published-package).