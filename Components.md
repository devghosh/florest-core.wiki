```json
// define two apis with different buckets
ap1:{
  Resource: "helloworld",
  Version:  "V1",
  Action:   "GET",
  BucketID: "hello1",
  Path:     "",
}

api2:{
  Resource: "helloworld",
  Version:  "V1",
  Action:   "GET",
  BucketID: "hello2",
  Path:     "",
}

service.RegisterResourceMapping("helloworld","hello")// register

Now a/b test can be run as:
curl -X GET -H 'bucket:{"hello":"hello1"}' "http://localhost:8080/florest/v1/helloworld"
curl -X GET -H 'bucket:{"hello":"hello2"}' "http://localhost:8080/florest/v1/helloworld"


```







Any external service that has to be accessed from florest is considered as a component. 
```json
    myWorkflow = new(WorkFlowDefinition) // create new workflow

	queryEnhancer := new(QueryEnhancer)
	myWorkflow.AddExecutionNode(queryEnhancer) // execution node
       
	urlResolver := new(UrlResolver)
	myWorkflow.AddExecutionNode(urlResolver) // execution node
        
	queryExecutor := new(QueryExecutor)
	myWorkflow.AddExecutionNode(queryExecutor) // execution node
        
	splitSearcher := new(SplitSearcher)
	myWorkflow.AddExecutionNode(splitSearcher) // execution node
        
	splitQResolver := new(SplitQResolver)
	myWorkflow.AddExecutionNode(splitQResolver) // execution node
        
	splitQExecutor := new(SplitQExecutor)
	myWorkflow.AddExecutionNode(splitQsplitQExecutorResolver) // execution node
        
	identifierExecutor := new(IdentifierExecutor)
	myWorkflow.AddExecutionNode(identifierExecutor) // execution node

    resultChecker := new(ResultChecker) // decision node
    myWorkflow.AddDecisionNode(resultChecker,identifierExecutor,splitSearcher) 

    myWorkflow.AddConnection(queryEnhancer,urlResolver) 
    myWorkflow.AddConnection(urlResolver,queryExecutor)
    myWorkflow.AddConnection(queryExecutor,resultChecker) 
    myWorkflow.AddConnection(splitSearcher,splitQResolver)
    myWorkflow.AddConnection(splitQResolver,splitQExecutor)
    myWorkflow.AddConnection(splitQExecutor,identifierExecutor)
    myWorkflow.SetStartNode(queryEnhancer) // starting node
        ...
        ...
        

``` 
Currently florest provides MongoDB, SQL and Cache components with one default implementation in each of them. Please check the below examples for its usage:-

1. [hellomongo](../blob/master/src/examples/hellomongo) -  A simple app which connects to mongo and performs `Insert`, `Update`, `Find`, `FindAll` & `Remove`. Refer [mongoNode](../blob/master/src/examples/hellomongo/hello_mongo.go) for the code.
2. [hellomysql](../blob/master/src/examples/hellomysql) - A simple app which connects to mysql and performs create table, insert, select & drop table operation. Refer [mysqlNode](../blob/master/src/examples/hellomysql/hello_mysql.go) for the code.
3. [helloredis](../blob/master/src/examples/helloredis) - A simple app which connects to redis and performs get & set on redis. Refer [redisNode](../blob/master/src/examples/helloredis/hello_redis.go) for the code.
4. [hellorediscluster](../blob/master/src/examples/hellorediscluster) - A simple app which connects to redis cluster and performs get & set on redis cluster. Refer [redisClusterNode](blob/master/src/examples/hellorediscluster/hello_redis_cluster.go) for the code.

Refer the [example config](https://github.com/jabong/florest-core#example-config) needed to run the above `hello*` examples.

## Component Architecture

This section will help users
 * To create new components.
 * To add new implementations for an existing component.

Each component should have the following

* _ComponentConfig:_ Configuration of a component. 
  * It should have a field, can be of any name, preferably `type`, using which the manager (which is like a factory) returns the appropriate implementation of a component. For example refer [SDBConfig](../blob/master/src/components/sqldb/sdb_config.go) for config parameters for connecting to SQL DB, [Dbname](../blob/master/src/components/sqldb/sdb_config.go#L12) in the example config differentiates different DBImpls. 
  * ComponentConfig should be part of ApplicationConfig. Check [here](https://github.com/jabong/florest-core/blob/master/src/examples/config/example_app_config.go#L18) and [example](https://github.com/jabong/florest-core/blob/master/README.md#example-config)

* _ComponentError:_ Generic error codes enclosing the actual error messages for a component should be defined here, so clients can handle it properly regardless of the underlying implementation. For example refer [SDBError](../blob/master/src/components/sqldb/sdb_errors.go) for SQL DB errors.

* _ComponentConstants:_ Global constants of a component should be defined here. For example refer [sqldb_constants](../blob/master/src/components/sqldb/sqldb_constants.go)

* _ComponentInterface:_ Methods which is generic to all component impls should be defined in this interface. It should take the ComponentConfig as input and initialise it. It should always return ComponentError in case of any error in any methods. For example refer [SDBInterface](../blob/master/src/components/sqldb/sdb_interface.go) for SQL DB interface.

* _ComponentImpl:_ All component impls should implement the ComponentInterface. For example refer [mysqlDriver](../blob/master/src/components/sqldb/mysql_db_impl.go) for MySQL implementation.

* _ComponentManager:_ It’s like a store where you can register any structure implementing ComponentInterface through Set() function. Set() takes (string,ComponentConfig,interface{}) as input, where object passed in interface must implement ComponentInterface. It initializes the object and stores in a component package level map using given key. Note, there is a mutex lock during the duration of function which prevents concurrent modification of map.

  Similarly, for using the registered object use the Get() function which takes (key string) as input and returns the ComponentInterface.
Refer [sqldb_manager](../blob/master/src/components/sqldb/sqldb_manager.go) for SQL DB example

The below diagram summarizes the components architecture explained above

[[images/ComponentArchitecture.png]]