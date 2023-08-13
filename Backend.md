# Introduction
The ICard App uses an Express backend which interacts with a MongoDB database, the backend is stored within its own folder

# Parts of the Backend
The code for the backend is stored within the directory "/backend/src". The top-level code is app.js, this is where the remainder of the backend code is directly/indirectly included. The following sections describes the backend parts and the directory where they can be found

## Routers (/backend/src/routes)
Routers are collections of api endpoints that are combined to form the complete set of api endpoints. The purpose of routers is the separate endpoints by their purpose (i.e. some endpoints are for accessing tabular data from the database, others are for uploading images into a bucket). Routers are imported into app.js at near the top of the file and are integrated into the express server towards the end of the app.js file. 

Within each router, one or more endpoints are defined. These definitions include an endpoint identifier, middleware and a call to a controller. When the backend server receives a request matching the identifier, the data in the request is accessed and can be modified by middleware before being consumed by the controller. 

## Models (/backend/src/models)
Models define schema for data contained within MongoDB such as vendors or students

## Validators (/backend/src/validation)
Validators confirm if data represents a valid model, therefore each model should have its respective validator. Validators are middleware used for checking data from forms and other api requests

## Controllers (/backend/src/controllers)
Controllers act as an interface between the backend server and the database. As the purpose of most endpoints are to interact with the database (CRUD operations), each endpoint should call a controller. 

## Components (/backend/src/components)
This folder contains a react component for the admin page

## Services (/backend/src/services)
Services are middleware that perform specialized tasks that are not related to the database (domain of the controllers) or data validation (domain of the validators). This includes session authentication and data uploading. 

# Database
The ICard app uses MongoDB web pages. There is a MongoDB server for development, staging and production. One of the three servers is chosen based on the environment variables defined. 
