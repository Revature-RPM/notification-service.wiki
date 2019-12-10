For this micro-service, you will need to add a number of environment variables. This iteration of the micro-service uses an Amazon RDS instance and SQS Message Queue. You should have a credentials setup for the notification-service to access the message queue, and IP permissions for accessing the database. Best practice for AWS access includes using an IAM user assigned with the least privilege necessary to access required services. In addition, you should use a temporary access key/secret key pair for the user you created.

RDS (Relational Database) Environment Variables
* ADMIN_ENDPOINT - RDS Endpoint for your notifications database.
* ADMIN_ROLE - RDS Database master role
* ADMIN_PASS - RDS Database password

SQS (Message Queue) Environment Variables
* MESSAGING_ACCESS_KEY - SQS Access Key
* MESSAGING_SECRET_ACCESS_KEY - SQS Access Key Secret
* MESSAGING_REGION - AWS messaging region Ex. us-east-1 for N.Virginia
* MESSAGING_QUEUE_URL - URL for the SQS queue

JWT (Java Web Token) Environment Variables
* RPM_ZUUL_ACCESS_HEADER
* RPM_ZUUL_ACCESS_SALT

Once you have these environment variables, can create the project inside of your IDE.

You should create a Simple Maven Project named notification-service, then import the project from the repo URL. Next, do a maven update so your project will read the pom file and update dependencies.