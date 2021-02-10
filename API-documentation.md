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
