API Management is setup through automation using Bicep together with Policies in XML files and an OpenAPI.yaml file to deploy the API to the API Management instance.

Something to note here is that there is an inbound policy which validates the JWT token when posting a new word. This will prevent unauthorized calls from reaching the backend server thus adding unnecessary load.