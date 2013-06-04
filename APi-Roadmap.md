# Scholarly RESTful API Road Map

## Short term goals (BEFORE SciPy 2013 (June23-June29))
* Users able to send POST request to article endpoint with standardized payload -- POST https://www.api.scholarly.io/v1/articles/ | {json} 

### Intermediate goals:
* Develop API framework architecture -- two endpoints /raw (unparsed raw) & /articles (standardized)
* Develop Scholarly standard JSON format including CSL format
* Implement API framework
* Hook database into API framework
* Implement validation for post/requests
* Get all of this onto an Amazon instance

## Long term goals
* Users able to send GET request to article endpoint requesting article by id -- GET {Accept: [json|xml]} https://www.api.scholarly.io/v1/articles/ID
* Users able to send GET request to article endpoint requesting all articles -- GET {Accept: [json|xml]} https://www.api.scholarly.io/v1/articles/
* Users able to send GET request to article endpoint requesting article by query -- https://www.api.scholarly.io/v1/articles/?date=2009&title=brains
* Determine what needs to be indexed

### Intermediate long term goals:
* Prep webserver / db to handle retrieval 
* Implement authentication scheme -- Integrate with OSF?
* Handle large data sets -- Paging is the most likely candidate.
* Implement XML and HTML return types. HTML via XSLT?

## General API Design Notes:

### Goals
* Provide full coverage of our problem domain
* Indefinitely maintain backwards comparability. Design architecture is key. Also, let's ride the alpha train as long as we feel necessary.
* Adhere to the REST constraints -- http://whatisrest.com/rest_constraints/index
* Use HTTP as our driver

### Documentation
* Documentation should be available both at GitHub as well as from the endpoint
* Document HTTP methods available as well as status codes used for all possible success/failures. Do. Not. Deviate. -- API consumers use this information to build _good_ crawlers. 
* Enumerate all resources and the respective methods available to them. Initially this will just be articles. 
* Include real examples in several languages on how to authenticate (when we implement authentication)

### Resources
* sample endpoint .../v1/articles
* Every resource _must_ have a unique URI. This URI should never change. The URL may but not the URI itself.
* Furthermore -- Move things that don't _need_ to be in the URI to the header. x-whatever
* Resource structure and how they are accessed (get/post) should not emulate the underlying structure. I.e.: we use MongoDB ObjectID's as the unique ids. Cool. What happens if we decide to switch to a graph database later? 

### Versioning
* Maintain backwards compatibility.
* Version type - Should it be in the the URL? A good argument can be made to have consumers send it as a custom header in the request. This keeps our URIs and requests cleaner.

### Dealing with large datasets
* Pagination vs Streaming -- Pagination is better for mobile devices and JSON formatting.

### Authentication
* When do we need it? 
* How do we want to do it? API keys vs OAuth.
