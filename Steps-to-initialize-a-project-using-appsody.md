# Steps to initialize a project using Appsody

## Installation
To install appsody CLI follow instructions for your OS - `https://appsody.dev/docs/installing/installing-appsody/`

## Steps to initialize
Follow these steps if you have access to Appsody stack and you would like to initialize project using Appsody.

1. To check the repo's available for you
   
   `appsody repo list`

2. To remove a repo
   
   `appsody repo remove <NAME>`

3. To check all the available templates
   
   `appsody list`

4. The repo with `*` before it's name is the selected one and if you to initialize a project from a template that is in a different repo you need to switch to that repo. To do that run the following command.

   `appsody repo set-default <repo-name>`
   `eg: appsody repo set-default kabanero`

5. To initialize a project using a template create the project directory and run the following command.
   
   `mkdir knative-springboot`

   `appsody init java-spring-boot2`

6. To build your project do the below command and it will locally build a docker image of your Appsody project. It   helps you to check that stack is stable and init is done correctly. You do not need to run build directly ever again.
    
    `cd knative-springboot`

    `appsody run`

    Open the application using the web browser at `http://localhost:8080`

    By default, the template provides the below endpoints:

      ```
       Health endpoint: http://localhost:8080/actuator/health

       Liveness endpoint: http://localhost:8080/actuator/liveness

       Metrics endpoint: http://localhost:8080/actuator/metrics

       Prometheus endpoint: http://localhost:8080/actuator/prometheus
      ```

For more details on the springboot stack, refer - `https://github.com/appsody/stacks/blob/master/incubator/java-spring-boot2/README.md`

Now you are all set to start adding features to your app!