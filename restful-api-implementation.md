# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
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
A list of all implemented resources. Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the Minimum requirements section from the Project work assignment. <em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

</bloquote>

</details>

---

### URI Resource Tree
```
api/ 
├── chefs/
│   └── {chef}
│       ├── cookbooks/
│       │   └── {cookbook}
│       └── recipes/
│           └── {recipe}
├── cookbooks/
│   └── {cookbook}
│       └── recipes/
│           └── {recipe}
├── recipes/
│   └── {recipe}
│       └── ingredients/
│           └── {ingredient}
└── ingredients/
    └── {ingredient}
```

### Resources

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|      Resource name      |                   Resource url                   |                                  Resource description                                  |      Supported Methods       | Implemented |
|:-----------------------:|:------------------------------------------------:|:--------------------------------------------------------------------------------------:|:----------------------------:|:-----------:|
|        All Chefs        |                   `/api/chefs`                   |                     A collection of all the users (UserCollection)                     |      **GET**, **POST**       |     Yes     |
|          Chef           |               `/api/chefs/{chef}`                |                                A single user (UserItem)                                | **GET**, **PUT**, **DELETE** |     Yes     |
|    Cookbooks by Chef    |          `/api/chefs/{chef}/cookbooks/`          |   A collection of all the cookbooks created by a specific user (CookbookCollection)    |      **GET**, **POST**       |     Yes     |
|    Cookbook by Chef     |     `/api/chefs/{chef}/cookbooks/{cookbook}`     |                      A cookbook of a specific user (CookbookItem)                      | **GET**, **PUT**, **DELETE** |     Yes     |
|     Recipes by Chef     |           `/api/chefs/{chef}/recipes/`           |     A collection of all the recipes created by a specific user (RecipeCollection)      |      **GET**, **POST**       |     Yes     |
|     Recipe by Chef      |       `/api/chefs/{chef}/recipes/{recipe}`       |                    A recipe created by a specific user (RecipeItem)                    | **GET**, **PUT**, **DELETE** |     Yes     |
|      All Cookbooks      |                `/api/cookbooks/`                 |                   A collection of all cookbooks (CookbookCollection)                   |           **GET**            |     Yes     |
|  Recipes in a Cookbook  |       `/api/cookbooks/{cookbook}/recipes`        |            A collection of all recipes in a cookbooks (CookbookRecipesCollection)             |      **GET**, **POST**       |     Yes     |
|  Recipe in a Cookbook   |   `/api/cookbooks/{cookbook}/recipes/{recipe}`   |                   A collection of all cookbooks (CookbookRecipesItem)                   | **GET**, **PUT**, **DELETE** |     Yes     |
|       All Recipes       |                 `/api/recipes/`                  |                     A collection of all recipes (RecipeCollection)                     |           **GET**            |     Yes     |
|         Recipe          |             `/api/recipes/{recipe}`              |                              A single recipe (RecipeItem)                              |           **GET**            |     Yes     |
| Ingredients from Recipe |       `/api/recipes/{recipe}/ingredients/`       | A collection of the ingredients used in a specific recipe (RecipeIngredientCollection) |      **GET**, **POST**       |     Yes     |
| Ingredient from Recipe  | `/api/recipes/{recipe}/ingredients/{ingredient}` |             An ingredient used in a specific recipe (RecipeIngredientItem)             | **GET**, **PUT**, **DELETE** |     Yes     |
|     All Ingredients     |               `/api/ingredients/`                |            A collection of all available ingredients (IngredientCollection)            |      **GET**, **POST**       |     Yes     |
|       Ingredient        |         `/api/ingredients/{ingredient}`          |                          A single ingredient (IngredientItem)                          | **GET**, **PUT**, **DELETE** |     Yes     |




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
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, and Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in Deadline 4.
</bloquote>

</details>

---

:pencil2: 
EatHelp conforms to the REST principles of Addressability, Uniform interface, and Statelessness. This is described in detail in this section. 
1. Addressability: 
Each resource has a particular URI. Whenever a client requests a particular resource from EatHelp, such as retrieving all the chefs, then they can use an HTTP GET method to get the requested information from the server using the `/api/chefs` URI. 
2. Uniform Interface: 
Uniform interface is the key differentiator that makes an API RESTful. Nowadays, the ubiquity of client devices either through laptops, mobile phones, desktops, etc., has increased, which makes it necessary that the clients can receive requests on any device in the same way. In a nutshell, different types of software applications should be able to interact in a uniform way with the server. 
The four elements of the Uniform Interface principle are implemented as discussed below: 
   1. Identification of resources: 
   The resources that a client requests have a particular URI identifier. 
   E.g. To retrieve all recipes from a particular chef, we would use `/api/chefs/{chef}/recipes`, where `{chef}` is the unique identifier (id) of the chef. 
   2. Manipulations of resources through representations: 
   The client receives a response that is represented in a JSON format. 
   E.g.
    ```json
    {
        "cookbook_id": 2,
        "name": "Super Meals",
        "user_id": 3,
        "description": "Recipes for busy Superheroes"
    }
    ``` 
   3. Self-descriptive messages of each request: 
   A server does not store any information about the requested resource by the client. Therefore, the client needs to send a particular description each time with a request. Like a resource named ‘All Chefs’ with URL identifier ‘/api/chefs’, has a resource description, ‘A collection of all the users (UserCollection).’
   4. HATEOAS (Hypermedia as the engines of the application state): 
   We need to implement Hypermedia concepts by including links for each response so that the client can discover other resources easily. 
   In this way, the implementation of generalizability has been achieved so that every kind of client can access the resources in a same way. 

3. Statelessness: 
The concept of statelessness instructs that the server should not store any information about the session data related to the client. When a client sends a request to access any resource, everything that the server needs to respond to that requested resource is included in the request as parameters, and the server does not need to get those parameters separately. The state during a particular request is stored within the request sent by the client and the server understands the nature of the request and responds accordingly.  Whereas the client can store the information about the session in its own context. This is advantageous in terms of scalability because there is no burden of inter-server interactions, and visibility is increased because there are no extra parameters added to the request from the server-side.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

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

:pencil2: 
URL converters are used in our resource URLs to convert the parameters to the format needed to identify the resource from the database.
We used the default converters used in Python, being the Integer converter. 
We decided to use the resource models' IDs as the parameters in the URL as they were unique to each resource item in the database. 
The converters were used on the following resource items:
- **_UserItem_** (`/chefs/<int:chef>`)
- **_CookbookItem_** (`/chefs/<int:chef>/cookbooks/<int:cookbook>`)
- **_RecipeItem_** (`/recipes/<int:recipe>`)
- **_RecipeIngredientItem_** (`/recipes/<int:recipe>/ingredients/<int:r_ingredient>`)
- **_IngredientItem_** (`/ingredients/<int:ingredient>`)

We did consider using a String converter for the **_UserItem_** resource by using the `username` of the user/chef instead of the `user_id`.
This may have been a better solution, since the `username` is also a unique field, and it would increase the readability of the URL.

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

:pencil2: 
The JSON schema validation was used in all the models to validate the incoming requests and provide information on the required properties.
It is a good way to ensure the data from the response body is in the correct data type and format, and this eases the process of appending and updating the database.
The static `json_schema` methods are mainly utilized for the body of the POST and PUT requests.
For each schema, we decided to include the properties of the non-nullable fields of the model to ensure that a value was passed for those fields.
These schemas can be found in the `models.py` file.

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

:pencil2: 

Caching was used in the **_IngredientItem_** and **_UserItem_** resources because those are the resources that wouldn't need to be changed or updated regularly once they are added.
We used a `SimpleCache` type of cache because it uses a local Python dictionary for caching, and our resources utilize a similar dictionary data structure to store the resource model data.

- **_IngredientItem_** (with its collective **_IngredientCollection_**) = uses _cache_ in GET method 
  - The **_IngredientItem_** is a model that contains the name of the ingredient (which is unique) and its id. 
  - Based on that, the recipe ingredients can be created using the `ingredient_id`, and updated without altering the **_IngredientItem_** resource itself. 
  - With that logic, the **_IngredientItem_** can be cached because it is the least likely resource to be changed or updated often.


- **_UserItem_** (with its collective **_UserCollection_**) = uses _cache_ in GET method 
  - Similar to the **_IngredientItem_**, the **_UserItem_** resource are unlikely to be altered from the database, so they can easily be accessed from the cache instead of constantly retrieving their unchanged data.


- **_CookbookItem_** (with its collective **_CookbookCollection_**) = does NOT use _cache_ in GET method 
  - The state of the cookbooks could change whenever a new cookbook is added or removed, or when recipes are added or removed from a particular cookbook.


- **_RecipeItem_** (with its collective **_RecipeCollection_**) = does NOT use _cache_ in GET method 
  - The recipes are constantly manipulated in this API, as they have several fields that can be updated. 
  - The same recipe in a different cookbook may be altered to a user's preference or improved.


- **_RecipeIngredientItem_** (with its collective **_RecipeIngredientCollection_**) = does NOT use _cache_ in GET method 
  - The recipe ingredients do not need to be cached because although they are unique within a specific recipe, there can be recipe ingredients which have the same amount, unit and ingredient. 
  - Perhaps the recipe ingredients of the same recipe in a different cookbook could be altered according to their calorie intake or removed to change the meal type.


- **_CookbookRecipesItem_** (with its collective **_CookbookRecipesCollection_**) = does NOT use _cache_ in GET method 
  - This resource only contains the cookbook_id and recipe_id which are used to connect the recipes to cookbooks. 
  - The GET method would mainly be used to see the many-to-many relationships between the two resources, so it may not be necessary to add it to the cache.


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

:pencil2: 

API authentication was not implemented at the moment since we don’t require session keys for user logins or API keys to restrict client access to certain API resources.

---

## Resources allocation
|   **Task**    |            **Student**            | **Estimated time** |
|:-------------:|:---------------------------------:|:------------------:|
|  Basic Implementation   |        Chubo Zeko       |       16 hrs       | 
| URL Converters, Schema Validation | Hamza Abdulla |       2 hrs        | 
| Wiki Documentation  |         Sehrish Khan        |       6 hrs        | 
|||| 


