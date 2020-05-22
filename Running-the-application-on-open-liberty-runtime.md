The Application already has all the changes needed to run on open liberty runtime. The purpose of this page is to show what changes we added to get it running.

1. Added `liberty-maven-plugin` to `pom.xml`.
2. Added `server.xml` under `src/main/liberty/config`
3. Created a Dockerfile. Check the file `Dockerfile.liberty`
4. run `./mvnw package`
5. run `./mvnw liberty:run`
4. Build the docker file `docker build -f Dockerfile.liberty -t knative-springboot-liberty .`


**Follow this tutorial if you want more details on containerizing springboot on liberty - https://openliberty.io/guides/spring-boot.html**
