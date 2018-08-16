In this example:
* the target deployment environment is set to Cloud Foundry
* A [Cloud Foundry Config Server](https://github.com/cloudfoundry/config-server) service named _MyConfigServer_ is added to the Cloud Foundry environment configuration
* The service _MyConfigServer_ is started
* The status of service _MyConfigServer_ is checked
* The service _MyConfigServer_ is stopped
* The service _MyConfigServer_ is removed from the Cloud Foundry environment configuration

```
> steeltoe set-target cloud-foundry   
> steeltoe add-service MyConfigServer -t cloud-foundry-config-server
> steeltoe start-service MyConfigServer
> steeltoe check-service MyConfigServer
> steeltoe stop-service MyConfigServer
> steeltoe remove-service MyConfigServer
```
