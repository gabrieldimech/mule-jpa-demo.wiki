This project is intended to demonstrate how to set up Spring JPA in a Mule project to use Hibernate ORM with MYSQL. The original project was cloned from [here](https://github.com/nirajtrip/mule-blog-dbservice-project/tree/master/mule-dbsaas-rest-project) , some changes have been made to the project:

1) inside the mule configuration file to use the new HTTP listener instead of inbound endpoint which is deprecated,
2) inside spring-config.xml such that 
3) inside the pom file such that dependencies included in the project work with Mule 3.6.1.

Note: The hibernate core library bundled with Mule may cause issues with running this example, to test the example I have removed this from the build.

Below is a list of examples on how to use the REST API described [here](http://www.appnovation.com/blog/mule-build-rest-api-database-crud-operations)

**Create employee** - POST http://localhost:8081/api/emp 

`{"employeeId": "108","firstName": "Charles","lastName": "Darwin","email": "darwin@gmail.com","phoneNumber": "408-000-1000","departmentName": "Science"} `

**Get all employees** - GET http://localhost:8081/api/emp/all

**Get employee by id** - GET http://localhost:8081/api/emp/108

**Update employee** - PUT http://localhost:8081/api/emp

`{"employeeId": "108","firstName": "Charles","lastName": "Darwin","email": "darwin@yahoo.com","phoneNumber": "408-000-1000","departmentName": "Science"} `

**Delete employee** - DELETE http://localhost:8081/api/emp/108