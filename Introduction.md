
Hi My name is soyam kapasiya and i have two years of experience as a Java Backend Engineer. I design and develop backend applications and microservices across domains like e-commerce, banking, and healthcare, primarily using Java and Spring Boot.

My core expertise lies in Java, Spring Boot, and RESTful API development. On the database side, I have worked with both SQL and NoSQL databases like PostgreSQL, Oracle, MySQL, and MongoDB.

From a DevOps perspective, I have used Git, Docker, and Jenkins. For code quality, I have worked with SonarQube, CodeQL, and Dependabot. I also follow Agile methodology and have used Jira and Rally for project management.

On the cloud side, I have worked with AWS services like S3, Lambda, and CloudWatch for logging. On Azure, I have used several services, including Azure Container Apps, Logic Apps, Application Insights, Key Vault, Log Analytics Workspace, Action Groups, and others.

When a user wants to update or cancel their plan at the end of the term (EOT), we schedule the request on another microservice called the Subscription Change Controller (SCC). When the EOT date becomes the current date, it picks up the request from the database and updates the subscription accordingly.

To talk about the core system, we have one contract with Gecko. Gecko is the main contract API, and for communication, we use asynchronous messaging with RabbitMQ. We publish messages to Gecko, and Gecko internally communicates with MuleSoft, SAP S/4HANA, and other core components. Once the request is validated and we receive a success response from the Gecko side, we update the status on our side accordingly.


In my recent Logistics project, OceanTrack, I developed and maintained multiple REST APIs supporting shipment tracking and logistics workflows. I worked extensively with Java, Spring Boot, PostgreSQL, Azure services, and performance optimization techniques. One of my key contributions was improving API response time from around 400 milliseconds to 200 milliseconds using Java concurrency and query optimization techniques.

Before that, I worked on Claim-It, a financial claims processing platform where I developed and maintained microservices responsible for claim submission, validation, approval, and reporting workflows. I also worked on service integrations, business rule automation, production support, and performance optimization.

Apart from my professional work, I have been building a personal project called HelpDesk Intelligence, where I am combining Java, Spring Boot, PostgreSQL, PgVector, RAG, and Large Language Models to create an AI-powered customer support platform capable of intelligent document search and knowledge retrieval.