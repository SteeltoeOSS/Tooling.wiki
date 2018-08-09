In this example, a [Cloud Foundry Config Server](https://github.com/cloudfoundry/config-server) service is defined and subsequently deployed to a [Cloud Foundry](https://www.cloudfoundry.org/) instance.

* Set the deployment target to Cloud Foundry
```
> steeltoe set-target cloud-foundry
```
* Create the Cloud Foundry Config Server named _MyConfigServer_
```
> steeltoe create-service MyConfigServer cloud-foundry-config-server
```
* Start _MyConfigServer_
```
> steeltoe start-service MyConfigServer
```
* Check _MyConfigServer_ status
```
> steeltoe check-service MyConfigServer
```
* Stop _MyConfigServer_
```
> steeltoe stop-service MyConfigServer
```
* Delete "MyConfigServer"
```
> steeltoe delete-service MyConfigServer
```

