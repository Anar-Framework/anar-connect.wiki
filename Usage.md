
#### 1. Create Connector :: Example


```
Path: /api/connect
Method: POST
RequestBody:{
    "name": "jdbc-example",
    "config": {
    	"connector.class": "io.confluent.connect.jdbc.JdbcSourceConnector",
    	"tasks.max": "1",
		"mode": "bulk",
    	"connection.url": "jdbc:postgresql://localhost:5432/mydbname?user=postgres&password=newpass",
    	"table.whitelist": "addresses",
		"topic.prefix": "jdbc-example-"
      }
}

```


#### 2. Update Connector :: Example


```
Path: /api/connect
Method: PUT
RequestBody:{
    "name": "jdbc-update-example",
    "config": {
    	"connector.class": "io.confluent.connect.jdbc.JdbcSourceConnector",
    	"tasks.max": "1",
		"mode": "bulk",
    	"connection.url": "jdbc:postgresql://localhost:5432/mydbname?user=postgres&password=newpass",
    	"table.whitelist": "addresses",
		"topic.prefix": "jdbc-update-example-"
      }
}

```


#### 3. Delete Connector :: Example


```
Path: /api/connect/{connectorName}
Method: DELETE

```


#### 4. Get all Connectors :: Example


```
Path: /api/connect/
Method: GET

```

#### 5. Get Source Connectors :: Example


```
Path: /api/connect/source
Method: GET

```


#### 6. Get Sink Connectors :: Example


```
Path: /api/connect/sink
Method: GET

```



#### 7. Resume Connector :: Example


```
Path: /api/connect/resume/{connectorName}
Method: GET

```



#### 8. Pause Connector :: Example


```
Path: /api/connect/pause/{connectorName}
Method: GET

```



#### 9. Restart Connector :: Example


```
Path: /api/connect/restart/{connectorName}
Method: GET

```


#### 10. Config of Connector :: Example


```
Path: /api/connect/config/{connectorName}
Method: GET

```



#### 11. Status of  Connector :: Example


```
Path: /api/connect/status/{connectorName}
Method: GET

```



#### 12. Details of Connector :: Example


```
Path: /api/connect/{connectorName}
Method: GET

```



#### 13. Restart task of Connector :: Example


```
Path: /api/connect/task/restart/{taskId}/{connectorName}
Method: GET

```



#### 14. Installed plugins :: Example


```
Path: /api/connect/plugins
Method: GET

```



#### 15. Verity Plugin Config for a  Connector :: Example


```
Path: /api/connect/varify-config/{pluginName}
Method: GET

```