# Install JDK 8
```sh
brew tap homebrew/cask-versions
brew update
brew cask install adoptopenjdk8
```

# Compilation Issues

## Could not initialize class org.codehaus.groovy.runtime.InvokerHelper

<details>
<summary>Sample Output</summary>
<p>

```console
./gradlew clean build

FAILURE: Build failed with an exception.

* What went wrong:
Could not initialize class org.codehaus.groovy.runtime.InvokerHelper

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output. Run with --scan to get full insights.

* Get more help at https://help.gradle.org

BUILD FAILED in 0s
```

</p>
</details>

Generate gradle wrapper file.
```bash
gradle wrapper
```

Update the gradle-wrapper.properties file
```
# vim gradle/wrapper/gradle-wrapper.properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-6.3-bin.zip
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```


## net.corda.core.serialization.internal.MissingSerializerException: Unable to create an object serializer for type class

<details>
<summary>Sample Output</summary>
<p>

```console
[1;31m[ERROR] 14:18:48,252 [main] transactions.TransactionBuilder. - The transaction currently built will not validate because of an unknown error most likely caused by a
                        missing dependency in the transaction attachments.
                        Please contact the developer of the CorDapp for further instructions. [errorCode=xzudhv, moreInformationAt=https://errors.corda.net/OS/4.4/xzudhv]
[m net.corda.core.serialization.internal.MissingSerializerException: data(net.corda.core.contracts.ContractState) -> Unable to create an object serializer for type class com.template.states.TemplateState:
Mandatory constructor parameters [arg0, arg1] are missing from the readable properties []

Either provide getters or readable fields for [arg0, arg1], or provide a custom serializer for this type
```

</p>
</details>

<img src="https://github.com/dennisholee/CordaDojo/blob/master/Wiki/Corda_Console_Explorer-Eclipse_Serialization_Exception.png" width="500" />

## Quasar Java Agent isn't running.

<details>
<summary>Sample Output</summary>
<p>

```console
QUASAR WARNING: Assertions enabled. This may harm performance.
QUASAR WARNING: Quasar Java Agent isn't running. If you're using another instrumentation method you can ignore this message; otherwise, please refer to the Getting Started section in the Quasar documentation.
QUASAR WARNING: Fibers are set to verify instrumentation. This may *severely* harm performance.
```

</p>
</details>

Locate quasar agent:

```console
find . -name *.jar -print | grep quasar
./build/nodes/.cache/apps/net.corda.node.Corda_4.4/quasar-core-0.7.12_r3-jdk8.jar
```
<img src="https://github.com/dennisholee/CordaDojo/blob/master/Wiki/Corda_Console_Explorer-Quasar_Agent.png" width="500" />


## FinalityFlow will record the notarised transaction locally

```console
java.lang.IllegalArgumentException: Do not provide flow sessions for the local node. FinalityFlow will record the notarised transaction locally.
```

Reference: [https://groups.io/g/corda-dev/topic/flow_issues_in_4_0_rc4/29986269?p=,,,20,0,0,0::recentpostdate%2Fsticky,,,20,2,0,29986269](https://groups.io/g/corda-dev/topic/flow_issues_in_4_0_rc4/29986269?p=,,,20,0,0,0::recentpostdate%2Fsticky,,,20,2,0,29986269)

Before
```java
FlowSession flowSession = initiateFlow(this.borrower);
FinalityFlow flow = new FinalityFlow(signedTx, flowSession);
```

After
```java
FinalityFlow flow = new FinalityFlow(signedTx, ListUtils.EMPTY_LIST);
```