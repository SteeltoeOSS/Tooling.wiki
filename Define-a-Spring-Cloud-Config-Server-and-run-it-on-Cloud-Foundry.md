In this example, a [Cloud Foundry Config Server](https://github.com/cloudfoundry/config-server) service is defined and subsequently deployed to a [Cloud Foundry](https://www.cloudfoundry.org/) instance.

* Create a Cloud Foundry Config Server name "MyConfigServer"
```
> steeltoe create-service MyConfigServer cloud-foundry-config-server
```
* Set the deployment target to Cloud Foundry
```
> steeltoe set-target MyConfigServer cloud-foundry
```
* Start the Cloud Foundry Config Server
```
> steeltoe start-service MyConfigServer
```
* Check the Cloud Foundry Config Server status
```
> steeltoe check-service MyConfigServer
```
* Stop the Cloud Foundry Config Server
```
> steeltoe stop-service MyConfigServer
```
* Undefine a Cloud Foundry Config Server
```
> steeltoe delete-service MyConfigServer
```

