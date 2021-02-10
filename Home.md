# API Documentation 
This is the API documentation for a small Continuous Integration Server.<br> 
The base URL of each endpoint will be determined by the address added to the web hook. <br>
Example base URL: https://1bf464d1c73e.ngrok.io

***

## Run CI-server 
Intended to be activated by a web hook on GitHub.Runs a server script to compile and test changes pushed to the dd2480-g18-Continuous-Integration repository on Github. Sets the commit status according the result of testing. Saves both the request and the build/test logs. 

```
POST /
```
### Parameters 
| Name    | Type   | In   | Description                                                               | 
|---------|--------|------|---------------------------------------------------------------------------| 
| ref     | String | query| Branch changes was made to, ex: ref:"refs/heads/david-#11-extractFromPostReq-feat"  |
| after   | String | query| Commit hash, ex: after:"cc76bb2"                                          |

### Code example
```
curl -d '{"ref":"refs/heads/david-#11-extractFromPostReq-feat","after":"cc76bb2"}'-H "Content-Type: application/json" -X POST https://1bf464d1c73e.ngrok.io/
```

### Response
```
Status: 200 OK
```



***



## Get information about a build
Returns an html document with information associated with a specific build given by its buildID. 

```
GET /build/{buildID}
```
### Parameters 
| Name    | Type   | In   | Description                                                               | 
|---------|--------|------|---------------------------------------------------------------------------| 
| buildID | String | path | Specifies the build you want returned. Returns 404 if build is not found. |

### Code example
```
curl -X GET https://1bf464d1c73e.ngrok.io/build/2
```

### Response
```
Status: 200 OK
```

```
<html><head><title>Build 4</title></head><body><div style="text-align: center; width: 100%;"><h1>Commit fa07481 on branch TEST_total_success built at 20210210_165707 with id 4</h1></div><div><h2>Install results</h2><div style="width: 100%; border: 2px solid"><p>[INFO] Scanning for projects...
[INFO] 
[INFO] -----------------------------< group18:ci >-----------------------------
[INFO] Building ci 1.0
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-dependency-plugin:2.8:resolve (default-cli) @ ci ---
[INFO] 
[INFO] The following files have been resolved:
[INFO]    org.eclipse.jetty:jetty-io:jar:7.0.2.v20100331:compile
[INFO]    org.eclipse.jetty:jetty-util:jar:7.0.2.v20100331:compile
[INFO]    javax.servlet:javax.servlet-api:jar:4.0.1:provided
[INFO]    org.junit.jupiter:junit-jupiter:jar:5.7.0:test
[INFO]    org.junit.jupiter:junit-jupiter-engine:jar:5.7.0:test
[INFO]    org.eclipse.jetty:jetty-http:jar:7.0.2.v20100331:compile
[INFO]    org.eclipse.jetty:jetty-continuation:jar:7.0.2.v20100331:compile
[INFO]    org.junit.jupiter:junit-jupiter-api:jar:5.7.0:compile
[INFO]    javax.servlet:servlet-api:jar:2.5:compile
[INFO]    org.eclipse.jetty:jetty-server:jar:7.0.2.v20100331:compile
[INFO]    org.opentest4j:opentest4j:jar:1.2.0:compile
[INFO]    org.junit.jupiter:junit-jupiter-params:jar:5.7.0:test
[INFO]    org.junit.platform:junit-platform-commons:jar:1.7.0:compile
[INFO]    org.apiguardian:apiguardian-api:jar:1.1.0:compile
[INFO]    org.junit.platform:junit-platform-engine:jar:1.7.0:test
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  4.014 s
[INFO] Finished at: 2021-02-10T16:56:37+01:00
[INFO] ------------------------------------------------------------------------
</p></div><h2>Build results</h2><div style="width: 100%; border: 2px solid"><p>[INFO] Scanning for projects...
[INFO] 
[INFO] -----------------------------< group18:ci >-----------------------------
[INFO] Building ci 1.0
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:3.0.2:resources (default-resources) @ ci ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory /Users/oscar/Desktop/dd2480-g18-Continuous-Integration/tmp_build/fa07481/dd2480-g18-Continuous-Integration/src/main/resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.8.0:compile (default-compile) @ ci ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to /Users/oscar/Desktop/dd2480-g18-Continuous-Integration/tmp_build/fa07481/dd2480-g18-Continuous-Integration/target/classes
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  4.028 s
[INFO] Finished at: 2021-02-10T16:56:45+01:00
[INFO] ------------------------------------------------------------------------
</p></div><h2>Test results</h2><div style="width: 100%; border: 2px solid"><p>[INFO] Scanning for projects...
[INFO] 
[INFO] -----------------------------< group18:ci >-----------------------------
[INFO] Building ci 1.0
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:3.0.2:resources (default-resources) @ ci ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory /Users/oscar/Desktop/dd2480-g18-Continuous-Integration/tmp_build/fa07481/dd2480-g18-Continuous-Integration/src/main/resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.8.0:compile (default-compile) @ ci ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-resources-plugin:3.0.2:testResources (default-testResources) @ ci ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory /Users/oscar/Desktop/dd2480-g18-Continuous-Integration/tmp_build/fa07481/dd2480-g18-Continuous-Integration/src/test/resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.8.0:testCompile (default-testCompile) @ ci ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 2 source files to /Users/oscar/Desktop/dd2480-g18-Continuous-Integration/tmp_build/fa07481/dd2480-g18-Continuous-Integration/target/test-classes
[INFO] 
[INFO] --- maven-surefire-plugin:2.22.1:test (default-test) @ ci ---
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running test.ExampleTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.188 s - in test.ExampleTest
[INFO] Running SuccessTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s - in SuccessTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  6.427 s
[INFO] Finished at: 2021-02-10T16:56:56+01:00
[INFO] ------------------------------------------------------------------------
</p></div></div></body></html>
```

***


## Get overview of build history
Returns an html document with information associated the build history. 

```
GET /allBuilds
```
### Parameters 
No parameters needed for this endpoint.

### Code example
```
curl -X GET https://1bf464d1c73e.ngrok.io/allBuilds
```

### Response
```
Status: 200 OK
```

```
<html>
    <head>
        <title>Build history</title>
    </head>
    <body style="vertical-align: center">
        <div style="display: inline-block; text-align: center; width: 100%;">
        <table>
        <tr>
            <th>Build id</th>
            <th>Commit id</th>
            <th>Branch</th>
            <th>Date</th>
            <th>Install result</th>
            <th>Build result</th>
            <th>Test result</th>
        </tr>
        <tr>
            <td>1</td>
            <td><a href=/build/1>45a1d97</a></td>
            <td>Kalle-#15-JSONpersistant-feat</td>
            <td>2021-02-05T15:00:11Z</td><td>Success</td>
            <td>Success</td><td>Success</td>
        </tr>
        <tr>
            <td>2</td>
            <td><a href=/build/2>45a1d97</a></td>
            <td>Kalle-#15-JSONpersistant-feat</td>
            <td>2021-02-05T15:00:11Z</td>
            <td>Failure</td><td>Failure</td>
            <td>Failure</td>
        </tr>
        </table>
        </div>
    </body>
</html>
```
