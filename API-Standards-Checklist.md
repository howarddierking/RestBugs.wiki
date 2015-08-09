# API Standards Checklist

## Do
* specify content-type header for all responses
* specify a concur_correlation_id for all responses
* specify either an ETAG or Last-Modified header for all responses (*TODO:* determine which one of these to standardize on)
* support options method for all resources
* serialize all responses as JSON by default (except for obvious cases like images)
* put the version number as a path segment in the URL
* format the version number as a single integer, prefixed with "v" (e.g. "v1")
* return links to all active versions in all responses via a response link header (*TODO:* look at http://tools.ietf.org/html/rfc5829 to see what link relationships to use)
* expose a version neutral resource in addition to the version specific resources; the version neutral should always return latest in addition to alternate version links
* return a 404 when a deprecated versioned resource URL is reuqested (*TODO:* is this the right behavior? Should it return a 404, redirect, other?)
* use lower case for all URIs
* specify a cache policy for all resources
* use query parameters to specify optional parameters where order doesn’t matter
* favor client-driven content negotiation over server-driven content negotiation; use server-driven content negotiation (e.g. accept header) only as an optimization or convenience
* serialize all date/time values as [UTC ISO-8601 format](http://en.wikipedia.org/wiki/ISO_8601)
* expose pagination functionality through a set of links with known link relationship types ('previous', 'next', 'first', 'last')
* use POST to create a new entity when the server is responsible for creating the resource identifier (URI)
* use PUT to create a new entity when the client is responsible for creating the resource identifier (URI)
* whenever a new resource is created, respond with a 201 status code and a 'location' header specifying the new resource identifier
* (*TODO:* do we want to mess with 202 response codes for async operations?)
* (*TODO:* do we want to mess with 204 response codes for async operations?)
* serialize hypermedia controls (links) in JSON using [JSON hyper-schema](http://json-schema.org/latest/json-schema-hypermedia.html#anchor17)
* check for ETAG or Last-Modified request header values on PUT/POST requests to enable optimistic concurrency
* provide documentation-generation facilities (*TODO:* The current Concur strategy is to use Swagger - however, it has a couple limitations such as the inability to support documenting headers and the assumption of a static URL namespace; the latter, in particular, works poorly when the API is hypermedia driven. Consider looking at Hydra for this functionality)



## Don't
* be overly dogmatic on the structure of URLs. Different services will structure URLs in a way that makes sense for them
* expose any surrogate keys as data values and expect the client to construct a URI by concatenating this value with something else; resource identifiers must always be fully qualified URIs
* provide query parameters (or any other facility) to enable the caller to control the data fetched from a backend data store (this effectively turns the service into one big remote code execution vulnerability) - this includes pagination