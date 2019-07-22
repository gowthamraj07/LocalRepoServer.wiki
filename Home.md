# Welcome to the LocalRepoServer wiki!


This project can be used as a temporary local nexus repository for maven and gradle based projects. To use this project as local nexus server, start the server with remote nexus urls as comma separated values, then set "http://localhost:8082/cache" as repository in maven and gradle projects, and clean build the projects respectively. For the first time, the dependencies will be downloaded, and will be re-used for later builds.

Most useful for projects with poor network connection, and projects without dependencies changes for long time.

### To start the server <br/>
$java -jar server-1.0.0.jar --repos=https://maven.google.com,https://jcenter.bintray.com/