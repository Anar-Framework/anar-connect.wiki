
#### 1. Create Connector :: example request body 

```

 
{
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