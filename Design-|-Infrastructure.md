# Infrastructure Design
Palaver is built on an event-driven architecture and utilizes a diverse selection of technology to achieve the best possible balance of performance, scalability and resiliency.

![Design Overview](https://github.com/waymirec/palaver/blob/main/overview.png)


## Technology Stack

### Kafka
Apache Kafka is an open-source distributed streaming platform developed by the Apache Software Foundation. It is designed to handle high-throughput, fault-tolerant, and real-time data streaming at scale. Kafka acts as a publish-subscribe messaging system that allows applications to send, store, and process streams of records in a fault-tolerant manner.

Apache Kafka is widely used in a range of applications, including real-time analytics, data pipelines, event-driven architectures, log aggregation, messaging systems, and microservices. Its high throughput, fault tolerance, and support for real-time stream processing make it a popular choice for building scalable and responsive data streaming solutions.


### RabbitMQ
RabbitMQ is an open-source message-broker software (sometimes referred to as message-oriented middleware) that acts as an intermediary for messaging protocols. It provides a common platform for sending and receiving messages by using queues. Messages can be queued until a receiving application is ready to process them, which enables asynchronous processing and can help decouple parts of a system. The software supports various messaging patterns including point-to-point, publish-subscribe, and request-reply. It is built on the Erlang programming language and provides support for a variety of client libraries and developer tools.



### Cassandra DB
Cassandra DB, or Apache Cassandra, is a highly scalable, distributed, and decentralized NoSQL database. It was initially developed at Facebook and later open-sourced and managed by the Apache Software Foundation. Cassandra is designed to handle large volumes of data across multiple commodity servers, providing high availability, fault tolerance, and linear scalability.

Cassandra is commonly used in scenarios that involve large-scale data storage and high write and read throughput requirements, such as in real-time analytics, time-series data, messaging systems, and applications with globally distributed users. It provides flexibility, scalability, and fault tolerance, making it a popular choice for handling big data challenges.



### Redis
Redis is an open-source, in-memory data structure store that is commonly used as a database, cache, and message broker. It stands for Remote Dictionary Server and is known for its speed, versatility, and simplicity. Redis stores data primarily in RAM, allowing for fast read and write operations.

Redis has a rich set of commands and offers client libraries for various programming languages. It is highly flexible and can be used in standalone instances or as part of a larger distributed system. Redis also supports persistence options, such as snapshotting and write-ahead logging, to ensure data durability.

Overall, Redis is a powerful and versatile tool that provides fast in-memory data storage and processing, making it popular for a wide range of applications that require speed, scalability, and real-time data handling.



### Keycloak
Keycloak is an open-source identity and access management (IAM) solution developed by Red Hat. It provides a single sign-on (SSO) system that allows users to authenticate and authorize access to multiple applications or services using a single set of login credentials.

Keycloak supports various identity protocols such as OpenID Connect, OAuth 2.0, and SAML (Security Assertion Markup Language). It acts as a centralized authentication server, enabling users to log in once and then access multiple applications without the need to authenticate separately for each one.

Keycloak offers features like user registration, user federation (integration with external identity providers such as LDAP or Active Directory), role-based access control, multi-factor authentication, and fine-grained authorization policies. It also provides capabilities for social login (using popular platforms like Google, Facebook, or GitHub) and supports customizable user interfaces.

Keycloak can be deployed as a standalone server or embedded within an existing application. It offers client adapters and SDKs for various programming languages, making it easy to integrate with different types of applications, whether they are web, mobile, or server-side applications.

Overall, Keycloak simplifies the management of user identities, enhances security, and improves the user experience by providing a unified authentication and authorization framework for applications and services.