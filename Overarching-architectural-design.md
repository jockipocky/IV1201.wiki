This is a preliminary design and not yet finalized.

# MVP - Model, view, presenter

The code for this project is structured according to the Model, view, presenter design pattern. The model contains the state of the application as well as active data, the presenter communicates this information to the view, and the view is the interface which the user can interact with to affect the state of the application (again, through the presenter).

On top of this, the system uses an integration layer which is responsible for forwarding communication between the model and the data layer.

# Client-side rendering with a monolithic architecture

????

# Frameworks

The web-app is developed using Node.js through GitHub-enabled collaboration. Additionally, the web-app is built using the Vue framework and will be deployed through the Platform-as-a-service Heroku. The database will be built using Heroku Postgres.