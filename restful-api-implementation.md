# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|UserCollection|/api/users/|Managing users (Add new user, and get all users)|POST, GET|YES|
|UserItem|/api/users/<<user:user>>|Get and modify single user|GET, PATCH|YES|
|ImageCollection|/api/images/|Managing images (Add new image, get all images)|POST, GET|YES|
|ImageItem|/api/images/<<image:image>>|Get and modify, and delete a single image|GET, PATCH, DELETE|YES|
|ImageCommentCollection|/api/images/<<image:image>>/comments/|Comments of an image|POST|YES|
|ImageCommentItem|/api/images/<<image:image>>/comments/<comment_id>/|Delete a comment from image|DELETE|YES|
|ImageLikeCollection|/api/images/<<image:image>>/likes/|Managing the likes of an image|POST, DELETE|YES|
|ReportedImageCollection|/api/images/<<image:image>>/report|Report an image|POST|YES|
---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

We have found functional tests to be immensely valuable in identifying and resolving several critical errors. These tests have helped us ensure the functionality and reliability of the implemented system.

One of the main errors that we encountered and successfully resolved through functional tests was related to data validation. By simulating various scenarios and inputs, the tests exposed instances where the system failed to properly validate user input, leading to potential data corruption or incorrect results. Another significant error that the functional tests helped us uncover was related to compatibility and integration issues. As the implementation involved multiple components and dependencies, it was crucial to ensure their seamless interaction. Last but not least, it made the implementation further easier because we could run the tests and make sure that further implementation does not affect any other parts of the system.

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

Here's a brief explanation of how our API meets the three REST principles:

1. Addressability: In our API, each resource is identified by a unique URI. The URI allows clients to locate and interact with the resource using the appropriate HTTP method. Here is an example of how our api endpoints are easilly addressible: `http://<base-url>/api/images/645747da55444b6c3d3936ee`. As you can see we can get an image via a GET method with having an the _image_id_.

2. Uniform interface: Our API follows the uniform interface principle, which means that it uses a standardized set of HTTP methods and response codes to interact with resources. For example, the GET method is used to retrieve a resource, the POST method is used to create a new resource, the PUT method is used to update an existing resource, and the DELETE method is used to remove a resource. Each HTTP method returns a standardized response code (e.g. 200 OK, 201 Created, 404 Not Found, etc.) to indicate the success or failure of the request. We approached to use a unifromed structure for returning the responses. You can see this structure in the following examples. Here is an example of returning data (return the list of users):
```
{
  "data": [
    {
      "email": "evan@gmail.com",
      "first_name": "Mehrdad",
      "gender": "male",
      "last_name": "Kaheh",
      "password_hash": "pbkdf2:sha256:260000$N33Rqt3K6Ha8MTz6$a6c092e00c3da2009649b26d81617e533de24913ebfe3179ac1f4af81e57fd30",
      "username": "Evan"
    }
  ],
  "error": null,
  "message": null
}
```

Here is an example of returning a message, and the UI can show this message to the user:
```
{
  "data": null,
  "error": null,
  "message": "User has been created"
}
```

3. Statelessness: Our API is totally stateless and independent to the others, which means that each request contains all the information necessary for the server to fulfill the request. The server does not maintain any state or session information between requests. The server would respond with a list of image that match the query parameters.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

We have successfully implemented a file management system, which was not specifically addressed in our course curriculum. During the development process, we recognized the importance of effectively managing unstructured data, such as files. To address this requirement, we incorporated MINIO, a powerful tool designed specifically for handling unstructured data storage.

By using **MINIO**, we were able to establish a reliable and efficient file management solution within our system. This tool offers a range of features and functionalities tailored to managing files, ensuring their availability, accessibility, and security.

In addition to the file management system, we took extra measures to optimize the deployment and scalability of our modules on the CSC infrastructure. **Dockerization** played a pivotal role in achieving this objective. By containerizing each module of our system, we ensured that they are isolated, portable, and easily deployable across various environments.

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

We used two major converters in this project, which are ImageConverter and UserConverter. Using these two items facilitated the data retrieval procedure in our application and also handles the error much easier.

```
class ImageConverter(BaseConverter):
    def to_python(self, id):
        db_model = models.Image.objects.get(id=id)
        if db_model is None:
            raise NotFound
        return db_model
        
    def to_url(self, db_model):
        return db_model.id
    
class UserConverter(BaseConverter):
    def to_python(self, username):
        db_model = models.User.objects(username=username).first()
        if db_model is None:
            raise NotFound
        return db_model
        
    def to_url(self, db_model):
        return db_model.username

```

The only resource we did not apply converter is the image comments. Although we put effort to make a hierarchical converter, it was not possible to fetch the image in the child CommentConverter. Here is the ideal converter we wanted to implement:
```
class CommentConverter(BaseConverter):
    def to_python(self, image, id):
        db_model = db.fetch()
        if db_model is None:
            raise NotFound
        return db_model
        
    def to_url(self, db_model):
        return db_model.id
```

Ideally we aimed to achieve handle this url with converters:
```
/api/images/{image:image}/comments/{comment:comment}
```

Unfortunately, due to some technical issues we mentioned (not loading image in the child converter), we had to convert the above url to the following format, which _comment_id_ is representative for the comment.
```
/api/images/{image}/comments/{comment_id}
```

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

As we have used Mongoengine and it coveres the binding errors, we have not used any schema validation.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

According to the documentation in Lovelace, we have used Flask-Caching, which is a simple Flask extension for adding caching support to your Flask applications. It provides a cache object that can be used to store data in memory, on disk, or in a distributed cache such as Redis or Memcached. We aimed to synchronized it with Redis. However, for some technical issues, we could not lunch it yet. As an alternative, we have used SimpleCache which is a built-in option in flask_caching.

The most important part of the application which needs caching was Image GET method. As a result, each image will be cached for 300 seconds.

```
class ImageItem(Resource):
    @cache.cached(timeout=300)
    def get(self, image):
        print("No cached")
        return Response(image.to_json(), status=200, headers=dict(request.headers))
```
Although caching can improve performance and reduce I/O delays, it also has some limitations. One of the main disadvantages is that it is not suitable for all resources in our scenarios. We cannot use caching for resources that need to be fetched directly from the database because their latest status is crucial. Here are some resources that we did not cache:

- API Keys: We fetch API keys every time because they may be removed or revoked.
- Image comments: If we cache user comments, and the user creates a new comment, they must wait to see their new comment.
- Users: We can cache users, but this requires an advanced caching mechanism with an intermediate layer that synchronizes updated entities and updates the cache accordingly.

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

For the authentication we have used the course materials, which explained thoroughly on Lovelace. Here is the key in models:

```
class ApiKey(Document):
    @staticmethod
    def key_hash(key):
        return hashlib.sha256(key.encode()).digest()
```

Respectively, we have to define a decorator in utils:

```
def require_key(func):
    def wrapper(*args, **kwargs):
        if request.headers.get("Api-Key") is None:
            raise Forbidden
        key_hash = models.ApiKey.key_hash(request.headers.get("Api-Key").strip()).hex()
        print(key_hash)
        db_key = models.ApiKey.objects(key=key_hash).first()
        if db_key is None:
            raise Forbidden
        print(db_key.key)
        if secrets.compare_digest(key_hash, db_key.key):
            return func(*args, **kwargs)
        raise Forbidden
    return wrapper

```

And finally by putting `@utils.require_key` before each method, we can protect it from anonymos calls. In this case there is just one problem that we could not solve. When we use decorator, the method dissapear from flasgger. We have investigated a great deal of time, but we could not fine any solution in this regard.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|API Schemas|Mehrdad Kaheh|10h| 
|API Implementation|Mehrdad Kaheh|20h| 
|Front End Application (Parallel)|Sepehr Samadi|30h| 
|Front End Application (Parallel)|Nazanin Nakhaie Ahooie|30h| 
|Test Cases|Danial Khaledi|20h| 
|Test Cases|Mehrdad Kaheh|20h| 
|Authentication|Mehrdad Kaheh|5h| 


