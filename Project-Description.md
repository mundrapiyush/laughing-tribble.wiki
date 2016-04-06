This simple application demonstrates a sample Web Application performing CRUD operations in a distributed environment.
Salient Features of the application are:

1. Operations exposed as REST Web-Service
2. CRUD operations performed against In-Memory Database
3. Utilizing caching for frequently accessed resource

In addition to above mentioned features, the application is deployed on Amazon Cloud. The architecture of the application can be found below:

![](http://www.gliffy.com/go/publish/image/10363839/L.png)

**High Availability**
The Amazon Elastic Load Balancer fronts the WebServers running on the Amazon EC2 Instances. 
This guarantees that incase of requests burst the load can be serviced without causing performance bottlenecks.
This can further be enhanced to provide the add the elastic compute capability by creating a snapshot of the instance
and creating an autoscaling group for all the related services.

**Edge Caching**
Amazon CloudFront provides the edge caching capability for the resources. Though the CloudFront is utilized for serving Static Content and Media, the application demonstrates the use of Edge Caching incase of a failure of the 
backend servers. Catalog Resources are cached by the CF with an expiration time of 1hr and hence can be served incase
of the downtime of the backend servers.

**InMemory Database**
HSQLDB is used with the purpose of providing an InMemory DB for the catalog resources. The Database is hosted on a seperate EC2 instance and the WebService connects to this DB-Instance for any kind of resource related operations.
Benefit of being inmemory can be found by an increased throughput for the DB queries.

**Maven Build**
The project follows the maven structure to compile and install the artifacts. By creating an S3 bucket, Maven and Git can be utilized to provide a automatic deployment process. With each push to the Git, amazon maven plugin can be triggered to upload the artifact (application .war) to S3 instance. WebServer can be configured to use S3 instance as physical folder for creating Application Context. 