Welcome to the LocalDataBase wiki!

var db:LocalDataBase = new LocalDataBase("MyDB.db");

db.createTable(User)
//.callHere(this, "viewStack")
  .createTable(Post)
//.callHere(this, "viewStack")
	.insertOrReplace(personal, this, "personalInsertedTest")
	//.insert(personal, this, "personalInsertedTest")
		.dropTable(Post, this, "dropPostTableTest")
		.deleteData(delUser)
		.selectWithCondition(User, "ID = 3", this, "selectWithConditionTest")
			.update(userUpdate, this, "userUpdateTest")
			.getTable(User, this, "receiveUsersTest")
			.callHere(this, "afterAll")
				.getLastId(User, this, "getLastIdTest")
				.clearTable(User, this, "clearTableTest");

Concepts for LocalDataBase:
1. For each instance of the class must be a single FIFO queue of SQL commands;
2. SQL commands are executed sequentially, according to the order of service methods call on object;
3. Service method signature must have optional parameters: object and a listener method which receive results of SQL query;
4. For each database table there must be a class/type with same name. Class fields and/or properties must be with the same name as database table columns;
5. Data passing from/to database as collection – vector of custom base type;
6. Formation of SQL similar expression should be carried out in the convenient form, chain of methods form, each them returns the modified instance of LocalDataBase object.

Work with the class has number of features:
1. To initialize a class instance, you need to call the constructor, passing the name of the existing or new database, if it was not created; and a database encryption key of the ByteArray type, which is an optional parameter. If encryption key specified, encryption will be applied to the newly created database;
2. Calling the chain of methods on one modified instance adopt with good practices of working with SQL queries and priority procedures. Please read “Understanding the asynchronous execution model” http://help.adobe.com/en_US/as3/dev/WS5b3ccc516d4fbf351e63e3d118666ade46-7d2b.html;
3. Due to the difference between ActionScript3 and SQLite3 types, when designing a class as table row, take into account that only public properties of the class can be transformed to table columns. Following types are permissible: Date, Boolean, int, uint, String. All other types will be ignored and discarded at table generation;
4. Each class which planned to generate table or intended to use for data transfer must contain a public property named as "id" of int type.

Class design notes
An important that the passing of SQL commands with parameters to execution must prevent mixing or layering of parameters for SQL sequential queries. Each LocalDataBaseCommand class contains a separate SQLStatement instance.
The SQL command queue is represented by a vector with elements of LocalDataBaseCommand type. The following fields are publicly declared in the LocalDataBaseCommand class:
Id of int type indicating the order of the command,
SqlCommand of SQLStatement type - contains a sql query and will be assigned to the "main" sqlStatement of LocalDataBase class object at time when query is executed,
ObjectListener is the object which contains specified ObjectListenerMethodName which receives the results of sql command execution...
ResultVectorClass of Class type - Class object that points to what typed vector class that must be generated to return the result of the SQL query,
CommandStarted and commandFinished - boolean SQL command execution markers.

/*LOCALDATABASE METHODS > SERVICE*/
		
		/** 
 		* Method returns current database path. Returns string.
		* Public Method available to any caller.
 		* @function
 		*/
		public function 	getDBName		():String
		
		/** 
 		* Method push objectListener method to command stack. Returns LocalDataBase instance (LocalDataBase).
		* ObjectListener method will be called in the general SQL and/or non SQL command order.
		* Public Method available to any caller.
 		* @function
		* @param {Object} objectListener - object which contains specified ObjectListenerMethodName.
		* @param {String} methodName - name of object method, which must not take an arguments.
 		*/
		public function 	callHere(objectListener:Object, methodName:String):LocalDataBase
		
		/** 
 		* Method returns string of all commands presence in executed command stack at call. Returns string.
		* Public Method available to any caller.
 		* @function
 		*/
		public function 	printExecutedCommands()		:String
		
		/** 
 		* Method creates database table based on class fields. Returns LocalDataBase instance (LocalDataBase).
		* Class name sets to the table. SQLTypeTransformer converts class field types to table column data types.
		* Public Method available to any caller.
 		* @function
		* @param {Class} for_class - base class for table generation.
		* @param {Object} objectListener (default = null) - object which contains specified ObjectListenerMethodName.
		* @param {String} methodName (default = null) - name of object method, which receives the results of sql command execution.
 		*/
		public function 	createTable(for_class:Class, objectListener:Object = null, methodName:String = null)	:LocalDataBase
		
		/** 
 		* Method prepare insert statement based on passed typed vector. Returns LocalDataBase instance (LocalDataBase).
		* Vector base type indicates table name, vector elements represent data to insertion.
		* Conflict-algorithm is not used.
		* Public Method available to any caller.
 		* @function
		* @param {Object} vector - typed vector which must be parsed to SQL insert statement.
		* @param {Object} objectListener (default = null) - object which contains specified ObjectListenerMethodName.
		* @param {String} methodName (default = null) - name of object method, which receives the results of sql command execution.
 		*/
		public function 	insert				(vector:Object, objectListener:Object = null, methodName:String = null)		:LocalDataBase
		
		/** 
 		* Method prepare insertOrReplace statement based on passed typed vector. Returns LocalDataBase instance (LocalDataBase).
		* Vector base type indicates table name, vector elements represent data to insertion.
		* InsertOrReplace Statement equivalent to using the standard INSERT form with the REPLACE conflict algorithm.
		* Public Method available to any caller.
 		* @function
		* @param {Object} vector - typed vector which must be parsed to SQL insertOrReplace statement.
		* @param {Object} objectListener (default = null) - object which contains specified ObjectListenerMethodName.
		* @param {String} methodName (default = null) - name of object method, which receives the results of sql command execution.
 		*/
		public function 	insertOrReplace		(vector:Object, objectListener:Object = null, methodName:String = null)		:LocalDataBase
		
		/** 
 		* Method prepare 'select * from table where condition' sql statement for specified tableClass and condition. Returns LocalDataBase instance (LocalDataBase).
		* Unsafe method. 
		* Public Method available to any caller.
 		* @function
		* @param {Class} tableClass - database table base class.
		* @param {Object} objectListener - object which contains specified ObjectListenerMethodName.
		* @param {String} methodName - name of object method, which receives the results of sql command execution.
 		*/
		public function 	selectWithCondition	(tableClass:Class, condition:String, objectListener:Object, methodName:String):LocalDataBase
				
		/** 
 		* Method get last id for specified tableClass. Returns LocalDataBase instance (LocalDataBase).
		* Public Method available to any caller.
 		* @function
		* @param {Class} tableClass - database table base class.
		* @param {Object} objectListener - object which contains specified ObjectListenerMethodName.
		* @param {String} methodName - name of object method, which receives the results of sql command execution 
		* (Object with ["MAX(id)"] field name!)
 		*/
		public function 	getLastId		(tableClass:Class, objectListener:Object, methodName:String)					:LocalDataBase
				
		/** 
 		* Method prepare update statement based for passed object. Returns LocalDataBase instance (LocalDataBase).
		* Object type indicate table name. All object data (properties/fields of simple types) updates relevant table row.
		* Public Method available to any caller.
 		* @function
		* @param {Object} object - object which data must be updated in the relevant table.
		* @param {Object} objectListener (default = null) - object which contains specified ObjectListenerMethodName.
		* @param {String} methodName (default = null) - name of object method, which receives the results of sql command execution.
 		*/
		public function 	update		(object:Object, objectListener:Object = null, methodName:String = null)				:LocalDataBase
				
		/**
		* Method prepare DROP TABLE statement to remove a table added with a CREATE TABLE statement. Returns LocalDataBase instance (LocalDataBase).
		* The table with the specified table-name is the table that's dropped. It is completely removed from the database and the disk file. 
		* The table cannot be recovered. All indices associated with the table are also deleted.
		* @function
		* @param {Class} tableOrClassName - base class indicate table which must be dropped.
		* @param {Object} objectListener (default = null) - object which contains specified ObjectListenerMethodName.
		* @param {String} methodName (default = null) - name of object method, which receives the results of sql command execution.
		*/
		public function 	dropTable	(tableOrClassName:Class, objectListener:Object = null, methodName:String = null)	:LocalDataBase
		
		/**
		* Method erase all data in the relevant database table. Returns LocalDataBase instance (LocalDataBase).
		* Method equivalent to sql statement 'delete from table' without a WHERE clause - all rows of the table are removed.
		* @function
		* @param {Class} tableOrClassName - base class indicate table which must be cleared.
		* @param {Object} objectListener (default = null) - object which contains specified ObjectListenerMethodName.
		* @param {String} methodName (default = null) - name of object method, which receives the results of sql command execution.
		*/
		public function 	clearTable	(tableOrClassName:Class, objectListener:Object = null, methodName:String = null)	:LocalDataBase
				
		/** 
 		* Method prepare delete statement based on passed object. Returns LocalDataBase instance (LocalDataBase).
		* Passed object must contain only assigned ID field to delete some data from table.
		* Public Method available to any caller.
 		* @function
		* @param {Object} o - object with assigned id field to delete data from relevant table.
		* @param {Object} objectListener (default = null) - object which contains specified ObjectListenerMethodName.
		* @param {String} methodName (default = null) - name of object method, which receives the results of sql command execution.
 		*/
		public function 	deleteData	(o:Object, objectListener:Object = null, methodName:String = null)			:LocalDataBase
		
		/** 
 		* Method prepare 'select * from' sql statement for specified  Class. Returns LocalDataBase instance (LocalDataBase).
		* Public Method available to any caller.
 		* @function
		* @param {Class} tableOrClassName - database table base class.
		* @param {Object} objectListener - object which contains specified ObjectListenerMethodName.
		* @param {String} methodName - name of object method, which receives the results of sql command execution.
 		*/
		public function 	getTable	(tableOrClassName:Class, objectListener:Object, methodName:String)			:LocalDataBase
