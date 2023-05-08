# Important information for Deadline 5

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4.

In addition, you must include an auxiliary service that interacts with your API (and possibly the client).

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client

## Client application description

### Overview

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>

</bloquote>

</details>

---

:pencil2: This ImageDirectory is a web application that allows users to view and manage images from an API. The application was built using Vue 3, a popular JavaScript framework for building user interfaces, and Vuetify, a material design component framework for Vue. Axios, a promise-based HTTP client, was used to handle API requests and responses.

## The application allows users to view images with their respective tags and descriptions from the API. Users can upload new photos to the API and delete existing photos from the API.

### Functional requirements

<details>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

:pencil2: A diagram of the client front page:
![ClientSide s](images/home.png)

---

## Client design

### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

</details>

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Here we have our main.js file with 3Components related to the header, body and the upload.

## </bloquote>

![ClientSide Frontend](images/frontend-diagram.jpeg)

---

</details>

---

:pencil2: _Add your diagrams here_

## Client implementation

<details>
<summary>
The user is able to see all the images form the api with the related tags and description:

GET /api/images: Retrieves all images with their respective tags and descriptions from the API

The uesr is able to delete a photo from the API:
DELETE /api/images/:id: Deletes an existing image from the API.

![ClientSide Frontend](images/3.jpg)

The uesr is able to upload a photo:
POST /api/images: Uploads a new image to the API.
![ClientSide Frontend](images/1.jpg)

If the upload form is empty, an error message will popUp:
![ClientSide Frontend](images/2.jpg)

</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: _Implement your client and include a few screenshots of the final version of the client to show that meets the requirements_

---

# Auxiliary Service

## Service description

### Overview

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.).

</bloquote>

</details>

---

:pencil2: _Write your description here_

The auxiliary service we provided handles the heavy load of loading and uploading images in our application. According to our research, loading images in a single application could be problematic due to the followings:

1. Large image file sizes: If the images being loaded are large in file size, it can slow down the page load time and increase the amount of data being transferred between the server and the client. This can cause delays in loading other content on the page and increase the overall load time.

1. Concurrent requests: When multiple users try to load images at the same time, it can create a heavy load on the server, especially if the server is not properly configured to handle multiple concurrent requests. This can lead to slow page load times and even server crashes.

1. Disk I/O: Loading images requires reading data from the server's disk or another I/O burst process. If the server is hosting a large number of images, this can cause disk I/O bottlenecks and slow down the server's performance.

1. Bandwidth limitations: The amount of bandwidth available to a server can be a limiting factor when loading images. If the server is hosting a large number of images and multiple users are trying to access them simultaneously, it can exceed the available bandwidth and cause slow page load times or even server downtime.

Regarding the above mentioned problems, we have decided to implement another service separately, which can serve the image upload/download processes. On the other hand, this service can fit in the concept of _Separation of Concerns_, since it can act as an intermediatory layer between the main application (Image Directory) and Object Storage service (MINIO).

When user uploads the photos, the Image Directory service sends the _request.files_ part to the Media Manager service and then, the Media Manager stores the image in MINIO service.

On the other hand, When user wants to get the image from the server, it sends the request to Media Manager, and it is the responsibility of Media Manager to fetch the image and sends it back to the client.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: _Put your diagram here_

![UML diagram of auxiliary service communication with other services](images/auxiliary-diagram.jpeg)

---

## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: _Do not need to write anything here. Implement your service_

---

## Resources allocation

| **Task** | **Student** | **Estimated time** |
| :------: | :---------: | :----------------: |
|          |             |                    |
|          |             |                    |
|          |             |                    |
|          |             |                    |
|          |             |                    |
