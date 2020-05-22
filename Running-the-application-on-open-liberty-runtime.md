The Application already has all the changes needed to run on open liberty runtime. The purpose of this page is to show what changes we added to get it running.

1. Added _liberty-maven-plugin_ to _pom.xml_.
2. Added _server.xml_ under _`src/main/liberty/config`_
3. Created a Dockerfile. Check the file _Dockerfile.liberty_
4. run _./mvnw package_
5. run _./mvnw liberty:run_
4. docker build -f Dockerfile.liberty -t knative-springboot-liberty .


**Follow this tutorial if you want more details on containerizing springboot on liberty - https://openliberty.io/guides/spring-boot.html**
