# Monolithic architecture with client-side rendering

![Initial system architecture diagram](https://media.discordapp.net/attachments/1460227800848928873/1464239348672237733/image.png?ex=69780a68&is=6976b8e8&hm=b0f54f05c35f89ea341eed113c95dbb52784014d6b0095333224d524ccf5861c&=&format=webp&quality=lossless)

We chose to develop a client–server architecture with a client-side rendered Single Page Application built in Vue.js and a separate REST API backend. The goal is to create a system that follows modern industry standards while remaining easy to develop and maintain. This backend encapsulates a stateless REST API which handles:

- Login and Account Management Service (Authentication, authorization, user accounts, and session handling)

- Applications Service (Handling of job applications from the applicant’s perspective)

- Recruiter / Application Management Service (Recruiter-facing functionality)

That is to say, the frontend consists of a single Vue.js application that is built and deployed as one unit, while the back-end consists of a REST API service using Express which exposes a set of functionalities for different business domains. We chose to do this in a monolithic way to reduce architectural complexity and make development easier while still supporting horizontal scaling and cloud deployment.

The frontend will be responsible for all presentation logic and user interaction using client-side rendering. The Vue.js application will communicate with the backend through HTTPS using a RESTful JSON API. Cross-Origin Resource Sharing (CORS) will be enabled to allow secure communication between the front-end and back-end, seeing as they will be deployed as separate cloud services. The goal is to host all of these web services using Heroku.

The back-end will be implemented as a stateless REST API. It will be responsible for authentication, authorization, business logic, validation, transaction handling, logging, and communication with the database. All persistent data will be stored in a single managed PostgreSQL database hosted on Heroku, to which we will migrate the previous SQL database that came with the assignment. The back-end service acts as the entry point to the data layer for its respective domain and enforces its own business rules.

The goal is for this design to be robust enough to enable future expansion such as the addition of a mobile client which could reuse the same REST APIs.

# MVVM/MVP front-end and layered back-end

The front-end will follow something like a MVVM design pattern, where the application's interface (View) will be separated from the business logic and data through a mediator which you could call a presenter in the MVP pattern (Model-view-presenter) or ViewModel in the MVVM pattern.

Our back-end monolith will also follow a layered architectural approach in order to separate concerns as well as possible. Including: a "view" layer exposing REST endpoints (acting as the entry point to our backend), and a controller handling HTTP requests, authentication and response formatting. A service layer containing business logic which implements the use case of the recruitment system we are trying to build. A repository layer responsible for accessing the external database (data layer). And lastly a domain layer which keeps representations of the relevant entities in our system (applications, users, etc).

The back-end will also host a simple GUI with documentation explaining the use-cases for the REST API as well as instructions for how to use it.

# Disclaimer

We are still learning about all these concepts and so this page might change a bit in the future.