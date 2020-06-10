# Miscellaneous

## User account to access the node manager
```sh
cd ~/demobench/${YYYYMMDDHHMMSS}/${NODE_NAME}
cat node.conf 
{
    "detectPublicIp" : false,
    "devMode" : true,
    "h2port" : 10009,
    "myLegalName" : "O=Bank of Breakfast Tea, L=Liverpool, C=GB",
    "p2pAddress" : "localhost:10005",
    "rpcSettings" : {
        "address" : "localhost:10006",
        "adminAddress" : "localhost:10007"
    },
    "rpcUsers" : [
        {
            "password" : "letmein",
            "permissions" : [
                "ALL"
            ],
            "username" : "guest"
        }
    ],
    "useTestClock" : true
}

```