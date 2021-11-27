## FAQ
- **a. 打包失败情况**
```
ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.12.4:test (default-test) on project jose4j: There are test failures.
[ERROR] 
[ERROR] Please refer to /Users/pro/MyProject/jrasp-opensource-plan/jrasp-agent/jrasp-jose4j/target/surefire-reports for the individual test results.
[ERROR] -> [Help 1]
```
解决方法：由于低版本的jdk8不兼容JWT导致，换一个高版本的jdk8重新build即可
