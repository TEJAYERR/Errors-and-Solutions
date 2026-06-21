## Explanation

# Error 1 - JDBC driver missing

- We have to include the JDBC driver for the database in pom.xml we are going to use, the deatils of it in the properties file.
- you have to provide details it is default if your application is not using any DB then you exclude it by default it is enabled.

# Solution :

- Disable JDBC @SpringBootApplication(exclude = { 
                    DataSourceAutoConfiguration.class, 
                    DataSourceTransactionManagerAutoConfiguration.class 
                })

- Insert relavent driver dependency into the pom.xml and provide details


# Error 2 - Database not responding

- Everything is fine but the DB service you selected might not be running in your computer or turned off.

# solution : 

- Just turn ON the service.