# Meetings notes

## Meeting 1.

- **DATE** : 06.02.2023
- **ASSISTANTS:** Ivan

### Minutes: 35 mins

_Summary of what was discussed during the meeting_
The main Idea of the project was discussed. whether or not we can use MinIo as our database, some test should be added.

### Action points

_List here the actions points discussed with assistants_

- Description should be improved. _**DONE: We have changed the description of the project according to the latest updates**_
- Need another service to add additional functionallity such as auxiliary service. _**Done: According to our meeting with Ivan we have added an auxiliary service, which is called Media Manager.**_
- Some parts in the description (concept) should be changed, because they are more actions than concepts. _**DONE: Add diagram and change the concepts**_
- Think about what additional APIs need to be used for the application. _**DONE**_
- A link to the flicker API and App repository should be added _**DONE: Added the urls and api document urls**_

## Meeting 2.

- **DATE:** 22.02.2023
- **ASSISTANTS:** Ivan

### Minutes: 45 mins

_Summary of what was discussed during the meeting_
We Mainly discussed whether or not we should use MinIo along with Mongo as our database. and also we talked about the architecture of the system.

### Action points

_List here the actions points discussed with assistants_

- Add Description and meeting notes in the repo _**Done**_
- Add a readme file in the root of repo (Add instructions, dependency information) _**Done**_
- Explain the properties in tables which are not convetional, such as tags, reported image - _**Done**_
- Explain the role of the Admin, aiTags - _**We decided not to implement this parts**_
- Where is the validation takes place? _**Done: On the business side**_
- Mongo should be the REST api and MinIO could be auxillary service _**Done**_ 

_Issues fixed_:
- Database Models _**DONE: Add the Models in the code and their relationships**_
- Readme _**DONE: Add the documentation in README file. We added Dependency Information and Instructions**_

## Meeting 3.

- **DATE:** 15 March
- **ASSISTANTS:** Ivan

### Minutes: 50 mins

The meeting was centered around improving the project by providing better documentation, explaining the use of Redis Cache, discussing the selection of specific resources, adding comments to the code, discussing database population and testing, developing test cases for the future, checking code, and addressing issues with image editing and HTTP methods.

### Action points

- Add reflection about test case implementation _**Done**_ 
- Add extra part (Media management with MINIO) _**Done**_
- Provide examples in the documentation. _**Done**_
- Discuss why you are using Redis Cache. _Ignored: We have not used Redis Cache_
- Explain why you catch only two resourcces and not the others. _**Done**_
- Explain why there are resources without converters. _**Done**_
- Add Comments to your code specially in the utils. _**Done**_
- Add some Links on how to set Up. _**Done**_
- Discuss how to populate the database, how to fill daata with the database and how to test. _**Done**_
- Develope the test cases for future. _**Done**_
- Check the code with **Pylint**. _**Done: Reached plus 8 score in Pylint**_
- To edit things related to the image (not image itself), you need to usePatch and not Pull. _**Done**_
- Edit the location headers and solve the issue with post (it wasnt working during the meeting.) _**Done**_

_Issues fixed:_
- Wiki Report - Resource Table: We adjusted the resources according to our implementations _**DONE**_
- Wiki Report - Addressability: We provided an example of addressibility _**DONE**_
- Wiki Report - Uniform Interface: We provided an example our responses _**DONE**_
- Basic Implementation - Code Quality: We refined it to >8/10 _**DONE**_
- Basic Implementation - Documentation: We add the documentation for all of the methods, modules and classes _**DONE**_
- Extras - URL Converters: Explain why there are resources without converter, or implement the converters. _**DONE**_
- Extras - Catching: We have added the justification why we did not use caching in other resources. _**DONE**_
- Extras - Authentication: We have added the api key generator and validated the user with api key _**DONE**_

## Meeting 4.

- **DATE:** 15 April
- **ASSISTANTS:** Ivan

### Minutes:

_Summary of what was discussed during the meeting_

### Action points

- You have bad request, consider different status _**DONE: added error message**_
- No need for reported image, remove it_**DONE**_
- Add the error message when the image is not found._**Adding 404 error**_
- Use patch for remove image collection _**DONE: Added another /user/patch, now we have two patch requests**_
- Add another patch, because you need to repeat the method _**DONE**_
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
