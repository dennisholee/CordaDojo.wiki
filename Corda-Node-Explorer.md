[https://www.corda.net/blog/introducing-the-corda-node-explorer/](https://www.corda.net/blog/introducing-the-corda-node-explorer/)

Download Explorer: [https://github.com/corda/node-explorer/releases.](https://github.com/corda/node-explorer/releases.)


```groovy
// https://github.com/corda/cordapp-template-java/blob/release-V4/build.gradle
task deployNodes(type: net.corda.plugins.Cordform, dependsOn: ['jar']) {
    ...
    node {
        name "O=PartyB,L=New York,C=US"
        p2pPort 10008
        rpcSettings {
            address("localhost:10009")
            adminAddress("localhost:10049")
        }
        rpcUsers = [[ user: "user1", "password": "test", "permissions": ["ALL"]]]
    }

}
```
<img src="https://github.com/dennisholee/CordaDojo/blob/master/Wiki/Corda_Console_Explorer-Login.png" width="500" />

|Field|Value|
|-|-|
|Node Hostname|127.0.0.1|
|Node Port|1009|
|RPC Username|user1|
|RPC Password|test|

<img src="https://github.com/dennisholee/CordaDojo/blob/master/Wiki/Corda_Console_Explorer-Node_Info.png" width="500" />

<img src="https://github.com/dennisholee/CordaDojo/blob/master/Wiki/Corda_Console_Explorer-Network_Info.png" width="500" />

<img src="https://github.com/dennisholee/CordaDojo/blob/master/Wiki/Corda_Console_Explorer-Executed_Flow.png" width="500" />