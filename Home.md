Welcome to the monopoly wiki!

The views.go file is the first place to look for backend HTTP handlers.

For the frontend, services are split into the API (makes HTTP requests) and the service middleware that uses them. The component files talk to the services to update the backend. The services subscribe to Observables and update them when backend operations complete. Components use async-pipe in their templates to render changes. 

The players component uses the players service players[] cache.