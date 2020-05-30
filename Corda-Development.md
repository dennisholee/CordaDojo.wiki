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



