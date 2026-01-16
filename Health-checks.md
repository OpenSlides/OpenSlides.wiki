Health checks are employed, so that services, developers and monitoring systems have a tangible and simple way to check the status of a service.

OpenSlides-Services are required to provide a dedicated health check route. This route needs to be pingable via programs like "curl" and adhere to the following standards:
* The route should be of the structure "/system/<service>/health", where <service> is replaced with an abbreviated version of the services name
** Non-distinct words that are part of the service like "openslides" or "service" are to be left out
** Example: The service "openslides-search-service" provides the health check route "/system/search/health"
* The health check route returns a JSON-Object and has its header type set to "application/json"
* The content of the JSON Response is '{ "healthy":true, "service":"<service>" }', where <service> is identical to the name used in the route path
** Example The service "openslides-search-service" returns the JSON Object '{ "healthy":true, "service":"search" }'