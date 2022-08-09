## Beginning Steps
1. Clone https://github.com/bh5k/ride_tracker.git and open in Eclipse
2. Add following dependencies. (spring jdbc verion depends on the project cloned)
```xml
                <dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-jdbc</artifactId>
			<version>4.3.6.RELEASE</version>
		</dependency>

		<dependency>
			<groupId>mysql</groupId>
			<artifactId>mysql-connector-java</artifactId>
			<version>6.0.5</version>
		</dependency>
```
3. Create ride_tracker schema in mysql workbench
4. Add following code in /ride_tracker/src/main/resources/jdbc-config.xml
```xml
	<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
		<property name="driverClassName" value="com.mysql.jdbc.Driver" />
		<property name="url" value="jdbc:mysql://localhost:3306/ride_tracker" />
		<property name="username" value="root" />
		<property name="password" value="1234" />
	</bean>
	
	<bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
		<property name="dataSource" ref="dataSource"/>
	</bean>
```

5. Download tomcat server v10


## Create records in database
1. Create table ride in mysql workbench
```sql
CREATE TABLE `ride_tracker`.`ride` (
  `id` INT NOT NULL,
  `name` VARCHAR(100) NOT NULL,
  `duration` INT NOT NULL,
  PRIMARY KEY (`id`));

```

![image](https://user-images.githubusercontent.com/94923421/183648115-52e4eb36-8c05-4206-b5b2-e653bd3dd132.png)

2. Put following coode in /ride_tracker/src/test/java/com/pluralsight/controller/RestControllerTest.java
```java
@Test(timeout=3000)
	public void testCreateRide() {
		RestTemplate restTemplate = new RestTemplate();
		
		Ride ride = new Ride();
		ride.setName("Gaara ride");
		ride.setDuration(35);
		
		restTemplate.put("http://localhost:8080/ride_tracker/ride", ride);
	}
```

3. Put in /ride_tracker/src/main/java/com/pluralsight/controller/RideController.java
```java
@RequestMapping(value = "/ride", method = RequestMethod.PUT)
	public @ResponseBody Ride createRide(@Requestbody Ride ride) {
		return null;
	}
```
