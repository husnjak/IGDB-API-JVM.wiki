## Github packages
The package that is pushed to the [Github Maven repository](https://github.com/husnjak/IGDB-API-JVM/packages) can be downloaded via Gradle.  
It requires a login that consists of you username and a [personal access token](https://github.com/settings/tokens) with the `read:packages` scope.

``` kotlin
repositories {
    mavenCentral()
    maven {
        name = "GithubPackages"
        url = uri("https://maven.pkg.github.com/husnjak/IGDB-API-JVM")
        credentials {
            username = "GITHUB_USERNAME"
            password = "GITHUB_PERSONAL_TOKEN" // packages:read

        }
    }
}

dependencies {
    implementation("io.github.husnjak:igdb-api-jvm:<version>")
}
```
