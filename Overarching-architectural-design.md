# Monolithic architecture with client-side rendering

We chose to develop a client–server architecture with a client-side rendered Single Page Application built in Vue.js and a separate REST API backend. The goal is to create a system that follows modern industry standards while remaining easy to develop and maintain.

Both the frontend and backend are implemented as monolithic applications. The frontend consists of a single Vue.js application that is built and deployed as one unit, while the backend consists of a single REST API service that exposes all server-side functionality. Although the system is distributed across multiple components (frontend, backend, and database), each component itself is monolithic rather than microservice-based. We chose to do this to reduce architectural complexity and make development easier while still supporting horizontal scaling and cloud deployment.

The frontend will be responsible for all presentation logic and user interaction using client-side rendering. The Vue.js application will communicate with the backend through HTTPS using a RESTful JSON API. Cross-Origin Resource Sharing (CORS) will be enabled to allow secure communication between the frontend and backend, which will be deployed as separate cloud services. The goal is to host both using Heroku.

The backend will be implemented as a stateless REST API. It will be responsible for authentication, authorization, business logic, validation, transaction handling, logging, and communication with the database. All persistent data will be stored in a managed PostgreSQL database hosted on Heroku, to which we will migrate the previous SQL database that came with the assignment. The backend will act as the single entry point to the data layer and enforce all business rules.

The goal is for this design to be robust enough to enable future expansion such as the addition of a mobile client which could reuse the same REST API.

# MVVM/MVP front-end and layered back-end

The front-end will follow something like a MVVM design pattern, where the application's interface (View) will be separated from the business logic and data (Model) through a mediator which you could call a presenter in the MVP pattern (Model-view-presenter) or ViewModel in the MVVM pattern.

Our back-end will also follow a layered architectural approach in order to separate concerns as well as possible. Including: a controller layer exposing REST endpoints (acting as the entry point to our backend) and handling HTTP requests, authentication and response formatting. A service layer containing business logic which implements the use case of the recruitment system we are trying to build. A repository layer responsible for accessing the external database (data layer). And lastly a domain layer which keeps representations of the relevant entities in our system (applications, users, etc).

The back-end will also host a simple GUI with documentation explaining the use-cases for the REST API as well as instructions for how to use it.

# Disclaimer

We are still learning about all these concepts and so this page might change a bit in the future.