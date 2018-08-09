In this example:
* the target deployment environment is set to Cloud Foundry
* A [Cloud Foundry Config Server](https://github.com/cloudfoundry/config-server) service named _MyConfigServer_ is defined
* The service _MyConfigServer_ is started
* The status of service _MyConfigServer_ is checked
* The service _MyConfigServer_ is stopped
* The service _MyConfigServer_ is undefined

```
> steeltoe set-target cloud-foundry   
> steeltoe define-service MyConfigServer cloud-foundry-config-server
> steeltoe start-service MyConfigServer
> steeltoe check-service MyConfigServer
> steeltoe stop-service MyConfigServer
> steeltoe undefine-service MyConfigServer
```
