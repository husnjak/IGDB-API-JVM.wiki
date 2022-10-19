# IMPORTANT
This Wiki is not for the PUBLIC, more for myself to "remember" how to update this project.

## Updating the Protocol Buffers
The [protobuf](https://api.igdb.com/v4/igdbapi.proto) file is downloaded automatically via `gradle build`. So it's a simple update, build, push, test, release.

## Updating MavenCentral
The project uses Github Actions to build and publish the JAR file.  
The project gets built after every commit.  
The project will only publish on `release`, unless manually released as a SNAPSHOT 
Once published as a new release go to [The nexus repository manager](https://s01.oss.sonatype.org/) and check [Staging Repositories](https://s01.oss.sonatype.org/#stagingRepositories).  
Select the new release and __close__ it, this starts the verification process.  
When the release has been closed you can __release__ it.  
The new release will take up to 2h to be synced to [MavenCentral](https://central.sonatype.dev/artifact/io.github.husnjak/igdb-api-jvm/1.0.7)

## Other stuff
* [Working with GPG keys and Sonatype](https://central.sonatype.org/publish/requirements/gpg/)
* [Publishing with Gradle](https://central.sonatype.org/publish/publish-gradle/)
* TODO - Look into the [gradle-nexus](https://github.com/gradle-nexus/publish-plugin/) plugin.
* [Jitpack](https://jitpack.io/#husnjak/IGDB-API-JVM)