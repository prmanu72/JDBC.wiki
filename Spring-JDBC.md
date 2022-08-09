## Beginning Steps
1. Clone https://github.com/bh5k/ride_tracker.git
2. Create ride_tracker schema in mysql workbench
3. Add following code in /ride_tracker/src/main/resources/jdbc-config.xml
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