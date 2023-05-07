# Meetings notes

## Meeting 1.

- **DATE** :06.02.2023
- **ASSISTANTS:** Ivan

### Minutes

_Summary of what was discussed during the meeting_
The main Idea of the project was discussed. whether or not we can use MinIo as our database, some test should be added.

### Action points

_List here the actions points discussed with assistants_

- Description should be improved.
- Need elasticsearch.
- Need another service to add additional functionallity such as auxiliary service.
- Open Id authentication like google can be used.
- Some parts in the description (concept) should be changed, because they are more actions than concepts.
- Think about what additional APIs need to be used for the application.
- A link to the flicker API and App repository should be added

## Meeting 2.

- **DATE:** 22.02.2023
- **ASSISTANTS:** Ivan

### Minutes

_Summary of what was discussed during the meeting_
We Mainly discussed whether or not we should use MinIo along with Mongo as our database. and also we talked about the architecture of the system.

### Action points

_List here the actions points discussed with assistants_

- Add Description and meeting notes in the repo
- Add a readme file in the root of repo (Add instructions, dependency information)-
- Explain the properties in tables which are not convetional, such as tags, reported image - _**Done**_
- Explain the role of the Admin, aiTags - _**Done**_
- Where is the valdation takes place? On the business side
- Mongo should be the REST api and MinIO could be auxillary service
- Another API should be added between the database and the business model
- Explain how many instances are there, how they differ and how are they related to eachother

## Meeting 3.

- **DATE:** 15 March
- **ASSISTANTS:** Ivan

### Minutes: 50 mins

The meeting was centered around improving the project by providing better documentation, explaining the use of Redis Cache, discussing the selection of specific resources, adding comments to the code, discussing database population and testing, developing test cases for the future, checking code, and addressing issues with image editing and HTTP methods.

### Action points

- Provide examples in the documentation. _**Done**_
- Discuss why you are using Redis Cache.
- Explain why you catch only two resourcces and not the others.
- Explain why there are resources without converters.
- Add Comments to your code specially in the utils. _**Done**_
- Add some Links on how to set Up.
- Discuss how to populate the database, how to fill daata with the database and how to test.
- Develope the test cases for future. _**Done**_
- Check the code with piplint.
- To edit things related to the image (not image itself), you need to usePatch and not Pull.
- Edit the location headers and solve the issue with post (it wasnt working during the meeting.)

## Meeting 4.

- **DATE:** 15April
- **ASSISTANTS:** Ivan

### Minutes:

_Summary of what was discussed during the meeting_

### Action points

- You have bad request, consider different status
- No need for reported image, remove it
- Add the error message when the image is not found.
- How can you read image comment.
- Use patch for remove image collection
- Add another patch, because you need to repeat the method. you can convert the delete method for comment in patch.
- Move the schema
- your Apis should use Hypermedia, depending on what you do.

## Midterm meeting

- **DATE:**
- **ASSISTANTS:**

### Minutes

_Summary of what was discussed during the meeting_

### Action points

_List here the actions points discussed with assistants_

## Final meeting

- **DATE:**
- **ASSISTANTS:**

### Minutes

_Summary of what was discussed during the meeting_

### Action points

_List here the actions points discussed with assistants_
