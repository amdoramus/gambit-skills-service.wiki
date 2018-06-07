## What is H2?
H2 is an open-source light-weight Relational Database Management System that can be embedded in Java applications. It can be configured to run as an in-memory database so that data will not persist on the disk.

## How is it used with the Question Service?
To integrate an H2 database with the application the following dependencies were added to the pom.xml:  
`<!-- Hibernate -->`  
`<dependency>`  
       `<groupId>org.hibernate</groupId>`  
       `<artifactId>hibernate-core</artifactId>`  
`</dependency>`  
`<dependency>`  
       `<groupId>org.hibernate</groupId>`  
       `<artifactId>hibernate-entitymanager</artifactId>`  
`</dependency>`  
`<dependency>`  
       `<groupId>org.hibernate</groupId>`  
       `<artifactId>hibernate-validator</artifactId>`  
`</dependency>`  

When starting up, the Skills Service communicates with the Config Service which grabs the information needed to connect to the database.

## Testing using H2
* Go to http://localhost:10006/h2-console/ in your web browser
* Enter `jdbc:h2:mem:jdbc:h2:mem:TEST;MVCC=true;DB_CLOSE_DELAY=-1;MODE=PostgreSQL` as the JDBC URL
* Log in as `sa` with no password
* Leave the other fields alone, and Connect
* From the H2 console, you can see the tables created using `schema.sql` with values from `data.sql`
* You can then use Postman to make mock requests to see if your database updates.