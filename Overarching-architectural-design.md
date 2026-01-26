# Microlithic architecture with client-side rendering

![System architecture diagram](https://media.discordapp.net/attachments/1460227800848928873/1464263708510523465/image.png?ex=69777858&is=697626d8&hm=1a7be4ff533fadd8d9dd3ea12e056bc005b2529465e920f7cc158a63d9c7800d&=&format=webp&quality=lossless)

We chose to develop a client–server architecture with a client-side rendered Single Page Application built in Vue.js and a separate REST API backend. The goal is to create a system that follows modern industry standards while remaining easy to develop and maintain. This backend is divided into three microlithic services, each implemented as its own REST API:

- Login and Account Management Service (Responsible for authentication, authorization, user accounts, and session handling)

- Applications Service (Responsible for handling job applications from the applicant’s perspective)

- Recruiter / Application Management Service (Responsible for recruiter-facing functionality)

That is to say, the frontend consists of a single Vue.js application that is built and deployed as one unit, while the backend consists of three separate REST API services that exposes server-side functionalities for different business domains. Although the system is distributed in this way, the architecture is still not microservice-based since the services are not fully autonomous and share infrastructure such as our database. We chose to do this to reduce architectural complexity and make development easier while still supporting horizontal scaling and cloud deployment.

The frontend will be responsible for all presentation logic and user interaction using client-side rendering. The Vue.js application will communicate with the backend through HTTPS using a RESTful JSON API. Cross-Origin Resource Sharing (CORS) will be enabled to allow secure communication between the frontend and backends, which will be deployed as separate cloud services. The goal is to host all of these web services using Heroku.

The backend will be implemented as stateless REST APIs. They will be responsible for authentication, authorization, business logic, validation, transaction handling, logging, and communication with the database - all within their respective domains. All persistent data will be stored in a single managed PostgreSQL database hosted on Heroku, to which we will migrate the previous SQL database that came with the assignment. Each backend service acts as the entry point to the data layer for its respective domain and enforces its own business rules.

The goal is for this design to be robust enough to enable future expansion such as the addition of a mobile client which could reuse the same REST APIs.

# MVVM/MVP front-end and layered back-end

The front-end will follow something like a MVVM design pattern, where the application's interface (View) will be separated from the business logic and data (Model) through a mediator which you could call a presenter in the MVP pattern (Model-view-presenter) or ViewModel in the MVVM pattern.

Our back-end microliths will also follow a layered architectural approach in order to separate concerns as well as possible. Including: a controller layer exposing REST endpoints (acting as the entry point to our backend) and handling HTTP requests, authentication and response formatting. A service layer containing business logic which implements the use case of the recruitment system we are trying to build. A repository layer responsible for accessing the external database (data layer). And lastly a domain layer which keeps representations of the relevant entities in our system (applications, users, etc).

The back-end will also host a simple GUI with documentation explaining the use-cases for the REST API as well as instructions for how to use it.

# Disclaimer

We are still learning about all these concepts and so this page might change a bit in the future. We are for example considering going back to an initial design which followed a monolithic architecture instead, still using REST, and following Leif's recorded lecture on specifically monolithic designs with client-side rendering. That would look something like:

![Initial system architecture diagram](https://media.discordapp.net/attachments/1460227800848928873/1464239348672237733/image.png?ex=69780a68&is=6976b8e8&hm=b0f54f05c35f89ea341eed113c95dbb52784014d6b0095333224d524ccf5861c&=&format=webp&quality=lossless)