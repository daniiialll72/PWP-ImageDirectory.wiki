# Important information for Deadline 2

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:

<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

---

:pencil2: _The table can have the following structure_

|       **Name**        |    **Type**    |       **Restrictions**        |       **Description**        |  **Characteristics**  |       **Links**       |
| :-------------------: | :------------: | :---------------------------: | :--------------------------: | :-------------------: | :-------------------: |
| Name of the attribute | Attribute type | Values that the type can take | Description of the attribute | Uniquenes, default... | keys and foreign keys |
|                       |                |                               |                              |                       |                       |
|                       |                |                               |                              |                       |                       |
|                       |                |                               |                              |                       |                       |

:pencil2: _Do not forget to include a diagram presenting the relations_

---

</bloquote>
</details>

In this section we will discuss about the database tools, the structure, ORM, and the data we store in each field.

### Research about the best solutions

The data that we are getting involved in this project can be separeted to two different types. 1. Image data (byte arrays) 2. Text data (user information, metadata of each image, etc)

Storing images in databases like MySQL and MongoDB can have some disadvantages. Here are a few of them:

- Increased storage overhead: Storing images directly in databases like MySQL or MongoDB can increase the storage overhead, as binary data typically takes up more space than other data types.

- Performance issues: Querying images stored in databases can be slower than querying other data types, due to the size of the data and the overhead of fetching and processing binary data.

- Limitations on file size: Databases like MySQL have limits on the maximum size of a single record, which can limit the size of the images that can be stored in the database. MongoDB, on the other hand, has a larger document size limit, but still, storing large images can impact performance and create issues with disk space.

- Complexity: Storing images in databases requires additional code and logic to handle the binary data.

- Data management: When images are stored in databases, it becomes more difficult to manage the data outside of the database, such as backing up and archiving data, or moving it to different storage locations.

As a result, we have decided to store images in a separate storage solution, which is called [MinIO](https://min.io/).

#### MINIO

[MinIO](https://min.io/) is an open-source object storage server that is designed to be highly scalable and performant. MinIO is designed to be simple to use and highly available, and it supports multi-cloud deployments.

Here are some key features of MinIO:

- Object storage: MinIO stores data as objects, which are essentially files with metadata. Objects can be any type of data, including images, videos, backups, and more.

- High performance: MinIO is optimized for high performance and is designed to handle large amounts of data with low latency.

- Scalability: MinIO is designed for horizontal scalability, meaning you can add more storage capacity by adding more servers.

- High availability: MinIO supports high availability through data replication, so you can ensure that your data is always available, even if one of the servers fails.

- Security: MinIO supports encryption and role-based access control, so you can secure your data and control who has access to it.

#### MongoDB

Regarding the three top high priority missions that our application shoul have, we selected MongoDB to store text-based data. These three high priority missions are:

1. Flexibility in storing document based data
2. High-performance in data retrieval
3. Supporting query language and data integration

(MongoDB)[https://www.mongodb.com/] is a popular NoSQL document-oriented database that provides a flexible and scalable database solution. Here are some more details about MongoDB and its features:

- Document-oriented data model: MongoDB stores data in documents, which are like JSON objects, and are stored in collections. This makes it easier to store and query complex data structures.

- Dynamic schema: MongoDB does not enforce a strict schema, which allows for more flexible and dynamic data structures. This means that you can store different types of data in the same collection, and you don't have to define the structure of your data beforehand.

- Scalability: MongoDB is designed for horizontal scalability, which means that you can easily add more servers to increase your database's capacity.

- High performance: MongoDB uses indexes to improve query performance, and it supports in-memory storage and other performance optimizations.

- Rich query language: MongoDB supports a rich query language that allows you to query data using complex conditions, perform aggregations, and more.

### Models and Table

As we have discussed in the previous sections, the proposed Image Directory application aims to provide users with a platform to upload and share their images with others. The user registration process will require basic information such as names, phone numbers, email addresses, and passwords, along with their interests for viewing other images. Once user registered, they can upload images and tag them. Lastly, users will have the ability to like and interact with each other's images. Last but not least, an administration layer oversee the proper functioning of the application (not implemented).

Accordingly all the above mentioned models will be presented in json-based architecture in MongoDB.

_In these models, we dont have ID, because pymongoEngine Adds the ID authomatically._

**Username Model:**

This is a class definition for a user in a document-based database. Each user is uniquely identified by their username and email. The username must match a regular expression defined by USERNAME_REGEX. Users also have a first name and a last name, which are required fields with a maximum length of 50 characters each. The gender of the user is an optional field, which can be set to 'male', 'female', or 'others'. Finally, the user has a password hash, which is a required field with a maximum length of 250 characters. The purpose of this class is to store information about a user in a database, such as their name, contact information, and login credentials. User model is illustrated in this shape:

```
class User(Document):
    username = StringField(required=True, unique=True, regex=USERNAME_REGEX)
    email = EmailField(required=True, unique=True)
    first_name = StringField(required=True, max_length=50)
    last_name = StringField(required=True, max_length=50)
    gender = StringField( choices=['male', 'female', 'others'])
    password_hash = StringField(required=True, max_length=250)
```

<hr>

**Image Model:**

This is a class definition for an image in a document-based database. Each image has a user_id, which is a reference to the user who uploaded the image. Images can also have a description, which is a string field with a maximum length of 150 characters, and a list of tags. The image file itself is stored as an embedded document in the file_content field. The image can also have a list of likes and comments, which are stored as embedded documents in the likes and comments fields, respectively.

The created_at field is a required DateTimeField that specifies when the image was uploaded, while updated_at is a DateTimeField that specifies the last time the image was updated. Finally, there is a is_abused BooleanField, which indicates whether the image has been reported or flagged for abuse. This field is required and defaults to False.

The purpose of this class is to store information about an image in a database, such as its content, metadata, and associated user information. This information can be used to display the image to users, allow users to interact with the image through likes and comments, and to manage reports of abuse.

```
class Image(Document):
    user_id = ReferenceField(User)
    description = StringField(max_length=150)
    tags = ListField(StringField())
    file_content = EmbeddedDocumentField(FileContent)
    likes = ListField(EmbeddedDocumentField(Like))
    comments = ListField(EmbeddedDocumentField(Comment))
    created_at = DateTimeField(required=True)
    updated_at = DateTimeField()
    is_abused = BooleanField(required=True, default=False)
```

Here are the EmbeddedDocuments that we discussed earlier:

```
class Like(EmbeddedDocument):
    user_id = ReferenceField(User)
    created = DateTimeField(required=True)

class Comment(EmbeddedDocument):
    id = ObjectIdField(required=True,
                        default=ObjectId,
                        primary_key=True)
    user_id = ReferenceField(User)
    text = StringField(required=True)

class FileContent(EmbeddedDocument):
    file_name = StringField(required=True)
    storage_id = StringField(required=True)
```

<hr>

**Reported images _(not implemented)_:**

```
{
    "_id": ObjectId,  //required
    "userId": ObjectId,  //required
    "imageId": ObjectId,  //required
    "reason": String,  //required
    "isAccepted": Bool  //required
    "createdAt": Date  //required
}
```

Description:

- isAccepted:The reported image has been viewed by the admin and either got accpted or denied as an abusing image.

<hr>

**Administrator model _(not implemented)_:**

This is a class definition for an administrator in a document-based database. Each administrator is uniquely identified by their username and email, where the username must match a regular expression defined by USERNAME_REGEX. Administrators also have a password field, which is required and stores their login credentials.

The created_at field is a required DateTimeField that specifies when the administrator account was created, while updated_at is a DateTimeField that specifies the last time the account was updated.

```
class Admin(Document):
    username = StringField(required=True, unique=True, regex=USERNAME_REGEX)
    email = EmailField(required=True)
    password = StringField(required=True)
    created_at = DateTimeField(required=True)
    updated_at = DateTimeField()
```

Constraints:

- Email: Standard email format

Description:
Admin role is capable of viewing the reported images and either accepting them as an abusing image or decline it.

<hr>

**MongoEngine ORM:**

As connecting directly to a database would come with so many difficulties, we approached this goal with a well-known Object-Relational Mapping (ORM) which is called [MongoEngine](http://mongoengine.org/). It is a popular ORM library for MongoDB based on PyMongo. it is containing tools for working with MongoDB, and is the recommended way to work with MongoDB from Python. It provides a simple interface for interacting with MongoDB, collections, and Python objects.

We had another option which is Pymongo. This library is also well known among ORM tools. Here are some justifications that we decided to use MongoEngine. It is more user-friendly and easier to work with than PyMongo because it provides a higher level of abstraction. With MongoEngine, developers can define document schema using Python classes, and work with data in a more object-oriented way. PyMongo, on the other hand, provides a lower-level interface, which gives developers more control over how they interact with the database.

Both tools have their own advantages and disadvantages depending on the use case. MongoEngine is better suited for our application that require a higher level of abstraction and want to work with data in a more natural way. PyMongo, on the other hand, is better suited for applications that require lower-level access to the database and want to leverage the full power of MongoDB's features.

**ER Diagram**

In this part you can see ER Diagram of the proposed method. We, however, should emphasise that this ER diagram might not cover all the aspects of our database model as the data model is in a json-style structure.

![ER Diagram of Image Directory Platform](images/ER-Diagram.png)

### Docker files

As all the applications will be published on stand-alone docker containers, we have used docker compose file to make deployment of all the applications easier. Here is the docker compose file of MINIO and MongoDB:

```
version: '3.8'
services:
  api:
    build: .
    ports:
     - "5000:5000"
    restart: unless-stopped

  mongo:
    image: mongo:latest
    container_name: mongo
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: 1234qwerty
    ports:
      - 27017:27017
    networks:
      - image_directory
    volumes:
      - mongo_data:/data/db
      - mongo_config:/data/configdb
    restart: always

  cache:
    image: redis:latest
    container_name: cache
    restart: always
    ports:
      - '6379:6379'
    volumes: 
      - cache:/data

  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: 1234qwerty
      ME_CONFIG_MONGODB_SERVER: mongo
      ME_CONFIG_MONGODB_PORT: "27017"
    ports:
      - 8081:8081
    networks:
      - image_directory
    depends_on:
      - mongo
    restart: always

  minio:
    image: minio/minio
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio_storage:/data
    environment:
      MINIO_ROOT_USER: admin
      MINIO_ROOT_PASSWORD: 1234qwerty
    networks:
      - image_directory
    command: server --console-address ":9001" /data
    restart: always

networks:
  image_directory:

volumes:
  mongo_data:
  mongo_config:
  minio_storage:
  cache:
```

In the code, on the other hand, we need to connect to our mongodb database and Minio via the following connection strings. We have used the following libraries:

```
mongoengine==0.27.0
minio==7.1.13
```

Here is the connection string of mongodb:
```
uri = f'mongodb://{username}:{password}@{server}:27017/{db_name}?authSource=admin&retryWrites=true&w=majority'
connect(db=db_name, username=username, password=password, host=uri)
```

And the connection string for Minio:
```
minio_client = Minio(
    "<IP>:<PORT>",
    access_key=<access_key>,
    secret_key=<secret_key>
)
```

## Database implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: _You do not need to write anything in this section, just complete the implementation._

---

## Resources allocation

|        **Task**        |      **Student**       | **Estimated time** |
| :--------------------: | :--------------------: | :----------------: |
|  Research about MINIO  | Nazanin Nakhaei Ahooei |         7h         |
|    Database Diagram    | Nazanin Nakhaei Ahooei |         1h         |
| Research about MongoDB |     Sepehr Samadi      |         3h         |
|  Database Structures   |     Sepehr Samadi      |         3h         |
|     Documentation      |     Mehrdad Kaheh      |         2h         |
|     Implementation     |     Mehrdad Kaheh      |         6h         |
|     Implementation     |     Danial Khaledi     |         6h         |
