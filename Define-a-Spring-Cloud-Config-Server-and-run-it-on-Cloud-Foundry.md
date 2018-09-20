**Initialize tooling and configure for Cloud Foundry deployment**
```
$ steeltoe init
Project initialized for Steeltoe Developer Tools  

$ steeltoe target cloud-foundry
steeltoe target cloud-foundry
checking cf ... cf version 6.39.0+607d4f8be.2018-09-11
checking if logged in ... yes
Target deployment environment set to 'cloud-foundry'.
```

**Create a Cloud Foundry Config Server service**
```
$ steeltoe add MyConfigServer config-server
Added config-server service 'MyConfigServer'

$ steeltoe status
MyConfigServer offline
```

**Deploy**
```
$ steeltoe deploy
steeltoe deploy
Deploying service 'MyConfigServer'

$ steeltoe status
MyConfigServer starting

$ steeltoe status
MyConfigServer online
```

**Undeploy**
```
$ steeltoe undeploy
Undeploying service 'MyConfigServer'

$ steeltoe status
MyConfigServer offline
```
