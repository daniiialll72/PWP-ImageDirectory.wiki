# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>

</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

1. Lacking of SSL Certificate and hosting on a domain:

	- Improvement: Obtain an SSL certificate and host the API on a domain with HTTPS.
	- Explanation: SSL (Secure Sockets Layer) certificate ensures secure communication between the client and the server by encrypting the data transmitted. Hosting our API on a domain with HTTPS provides trust, security, and better user experience.
	- Development in Flask: To enable HTTPS, we can obtain an SSL certificate from a trusted certificate authority (CA) and configure our Flask application to use it. Flask supports running on HTTPS with the help of a web server, such as Nginx or Apache, which handles SSL termination and proxies requests to our Flask application. We can follow Flask's documentation and the specific documentation for our chosen web server for implementation details.

1. Image compressors in the client and backend side for huge images:

	- Improvement: Implement image compression techniques to reduce the size/quality of large images.
	- Explanation: Large image files can cause slow loading times and consume excessive bandwidth. Compressing images can significantly reduce their file size without a significant loss in visual quality, improving performance and reducing data transfer requirements.
	- Development in Flask: On the client-side, we can use image compression libraries or techniques, such as Pillow, to compress images before uploading them to the server. On the backend, we can use Python libraries like Pillow or third-party tools like ImageMagick to perform image compression. we can define an API endpoint in Flask to handle image compression requests, process the uploaded image, and return the compressed version to the client.

1. Uploading images asynchronously and removing images that need to be deleted:

	- Improvement: Enable asynchronous image uploads and implement image deletion functionality.
	- Explanation: Uploading images asynchronously improves the responsiveness of our client application and allows users to continue using the application while the upload is in progress. Additionally, providing an option to delete images that are no longer needed ensures efficient storage usage.
	- Development in Flask: we can implement asynchronous image uploads using techniques like AJAX or WebSocket communication between the client and server. Flask-SocketIO is a popular extension that provides WebSocket support for Flask applications. For image deletion, we can define an API endpoint in Flask that receives a request to delete a specific image, and then handle the deletion logic on the server side by removing the corresponding image file.

1. Adding hypermedia to the API:
	- Improvement: Enhance our API with hypermedia controls to improve discoverability and navigation within the API.
	- Explanation: Hypermedia is an important aspect of RESTful APIs that allows clients to navigate and interact with the API dynamically. By including hypermedia controls in our API responses, we provide clients with links and additional information to discover and access related resources. This improves the flexibility and maintainability of our API.
	- Development in Flask: It was fully described in the course materials.

1. Lack of user login, user registration, and profile page for the user:
	- Improvement: Implement user login, user registration, and a profile page for users.
	- Explanation: User management features are essential for many applications. By providing user login functionality, users can securely authenticate themselves and access personalized resources. User registration allows new users to create accounts, while a profile page allows users to view and manage their personal information, settings, and preferences.
	- Development in Flask: To implement user login and registration, we can utilize Flask extensions like Flask-Login or Flask-User. These extensions provide easy integration for user authentication and session management. They handle tasks such as user registration, login/logout, password hashing, and authentication middleware. Additionally, we can create a profile page by defining a route in Flask that displays user-specific information and allows users to update their profile details. This page can be accessed only by authenticated users, ensuring privacy and security.

1. Dockerizing the client Vue application:

	- Improvement: Containerize the client Vue application using Docker.
	- Explanation: Dockerizing our client application provides numerous benefits, such as improved portability, easier deployment, and consistency across different environments. It allows we to package the application and its dependencies into a container, ensuring that it runs consistently on any system that has Docker installed.

1. Adding a GET method for searching images based on tags or description:

	- Improvement: Implement a GET endpoint in our API to allow users to search for images based on tags or descriptions.
	- Explanation: Searching for images based on specific criteria provides users with a convenient way to find relevant images within our application. By adding a search functionality, users can easily discover images based on their associated tags or descriptions, enhancing the overall usability of our application.

We believe that by addressing these improvements in our RESTful API and client application, we can enhance security, performance, user experience, and overall functionality.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

If we had started the project after completing this course, there are several things we would have done differently to improve the development process. One key aspect that stands out is starting to write unit tests sooner, ideally during the early stages of development rather than introducing them later in the project, Secondly, We could have investigated more about the tools. At first we had to change the ORM library from pymongo, to MongoEngine, and it added a great deal of work. Next, there were some poor communication at the early stage of the project, and it led us in a bad situation, but we strived to get out of there with couple coding. Here, we discuss each part separately.

1. Starting to write Unit Test in the early stage of the project. We could reach the following benefits:
	- Early bug detection: Writing tests from the beginning helps catch bugs and regressions early in the development process, allowing for quicker identification and resolution.
	- Improved code quality: Unit tests encourage writing modular and testable code, leading to better software design and improved code quality overall.
	- Faster development iterations: Having a comprehensive suite of tests enables more confident refactoring and modifications, reducing the fear of introducing new issues and accelerating the development process.
	- Easier collaboration: With unit tests in place, it becomes easier for multiple developers to work on the codebase concurrently, as tests act as documentation and provide assurance of correct behavior.

1. Insufficient planning. We could have benefit from right planning: 
	- Jumping straight into coding with good planning can lead to a better place. It's important to spend adequate time on project planning, including defining clear goals, identifying requirements, and creating a well-thought-out project roadmap.

1. Lack of documentation: Failing to document code, system architecture, or project-related information has made difficulties for future maintenance, knowledge sharing, and onboarding of new team members. We learned that we had to document each code exactly when we wrote them.

1. Inadequate error handling: Neglecting proper error handling and logging made it challenging to identify and debug issues. We should have implemented robust error handling mechanisms, log meaningful error messages, and handle exceptions gracefully.

1. Over engineering the project and not concidering the bullet points we should have met in the course: We have used a wide tools, and it made us difficult to create an orchestration. So, it was a bit challenging to come up with the learning curves such as MongoEngine, Minio, Flask, Flask.restful, and Flasgger.

---

## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

During the course of the project, we encountered both challenges and areas that were relatively easier to handle. The difficulties we faced primarily revolved around the following aspects:

1. Unit testing implementation: One of the main difficulties we encountered was the delayed implementation of unit testing. Introducing unit tests in the middle of the project proved to be a challenging task. We realized that starting unit testing earlier in the development process would have been more beneficial. This delay made it harder to retrofit the existing codebase with comprehensive unit tests, resulting in additional effort and time spent on testing.

2. Integration of hypermedia controls: Adding hypermedia controls to our RESTful API posed some challenges. While we recognized the importance of hypermedia for API discoverability and navigation, we found it time-consuming to fully implement hypermedia features. It required careful consideration of the API design and finding the appropriate libraries or tools to integrate hypermedia capabilities seamlessly.

3. Unfamiliarity with the libraries and course requirements: One of the initial difficulties we faced was unfamiliarity with some of the libraries and technologies required for the project. Although all the team members have worked with other languages such as C# and PHP, it was difficult to adapt and comply coding mindset in Pyhon. This lack of familiarity slowed down our progress during the early stages as we needed time to learn and understand the usage of these tools. We had to invest additional effort in researching and familiarizing ourselves with the libraries, frameworks, and concepts specified by the course requirements. However, by dedicating time to learning and leveraging available resources, we were able to overcome this challenge and proceed with the project.

4. Workload of exercises and the project: Another challenge we encountered was the workload of both the course exercises and the project itself. Balancing the time and effort required for completing the exercises while simultaneously working on the project was demanding. It often required effective time management and coordination among team members to ensure all tasks were completed within the given timeframe.

5. Covering all the bulletpoints in the deadlines: Unfortunately in spite of putting a great deal of efforts by peer programming before each deadline, we could not get a good mark. This fact demotevated us at some points, but we finalized everything for the final deliverable and fixed all the issues.

On the other hand, there were aspects of the project that were relatively easier to handle:

1. Familiarity with the concept of HTTP requests, RESTful, and JSON formats: We found ourselves at an advantage in terms of understanding the fundamental concepts of HTTP requests, RESTful APIs, and JSON formats. Having prior knowledge and experience in these areas allowed us to quickly grasp the core concepts required for developing the API and client application. This familiarity significantly reduced the learning curve and enabled us to focus more on implementing the functionality rather than struggling with basic concepts.

1. Dockerizing the client Vue application: Containerizing the client Vue application using Docker was a smoother process. We found it relatively easier to package the application and its dependencies into a container. By following established best practices and utilizing the Docker ecosystem, we were able to achieve improved portability and simplified deployment for the client application.

1. Developing the backend side with Flask: Working with Flask as our backend framework proved to be a relatively straightforward experience. We were able to leverage the simplicity and flexibility of Flask to develop the API endpoints and handle the necessary business logic. The well-documented nature of Flask and its extensive ecosystem of libraries allowed us to adapt and incorporate different functionalities seamlessly into our project. This streamlined development process enabled us to progress efficiently and meet project milestones effectively.

1. Working with Git and source control: Given our previous experiences working with Git and source control, managing the project's codebase using version control was a smooth and familiar process. We were able to utilize branching, merging, and other collaborative features of Git effectively. This proficiency with source control facilitated seamless collaboration, enabling us to work concurrently on different aspects of the project while maintaining a well-organized codebase and ensuring version control best practices.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

The course was quite nice and educative, providing valuable insights into the world of web development. The workload was substantial, which pushed us to expand our knowledge and skills in a practical manner. However, we found the scoring system to be quite challenging, requiring significant effort to achieve high marks. It might be beneficial to consider a grading system that strikes a balance between rigor and achievable goals.

Regarding the course materials, there were very few instances where they felt a bit old-fashioned. However, we understand that these materials aimed to provide a thorough understanding of how the World Wide Web works, which was achieved effectively.

Team management was a challenging aspect of the course, but it provided us with valuable lessons in collaboration and coordination. As a team, we learned to navigate through the complexities of working together, and these experiences will undoubtedly prove beneficial in our future careers.

We must thank the instructor, Ivan, for his dedication and support throughout the course. His willingness to invest significant time in investigating our code and providing guidance was highly appreciated.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Group Meeting and Creating Document|Mehrdad Kaheh|3h| 
|Group Meeting and Creating Document|Nazanin Nakhaei Ahoie|3h| 
|Group Meeting and Creating Document|Sepehr Samadi|3h| 
|Group Meeting and Creating Document|Danial Khaledi|3h| 
