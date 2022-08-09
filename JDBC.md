### About forName
Class.forName("Test")
* loads the class Test and hence executes static blocks in Test

Class.froName("Test").newInstance();
* creates object of class Test and hence executes static and instance blocks of Test

In case of loading JDBC driver in Java, forName executes the static block in com.mysql.jdbc.Driver. 


Static block in Driver creates object of jdbc sql Driver
```Java
// static block of Driver class
java.sql.DriverManager.registerDriver(new Driver());
```

```Java
Class Test{
	static{
		System.out.println("Static block");
	}
	
        // Instance block
	{
		System.out.println("Instance block");
	}
}
```