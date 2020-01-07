## Work Strategies(advice):
- To display the data on the front-end:
   - use query to search data from the database and populate it on the front page. Create variables in the front page and set it into the text field
- We can set up our own [database](https://documentation.bonitasoft.com/bonita/7.5/database-configuration) for business use(h2 is designed as test-driven) once we are familiar with the database
- Document storage: In most case, business documents are stored in external system like a CMS( content management system) and accessed by other applications. Use connectors to manipulate a document in a process instance

- In a systematic view, we'd better create the Instantiation form based on contract(if any) in the pool.

- If we delete a contract in a pool, remember to delete corresponding operation(s) 
or it will throw "error when trying to create bar for process"

- Multi-instantiation: When initiating some values, we can use values in the existing list: see [iteration](https://documentation.bonitasoft.com/bonita/7.10/iteration)

- The application page can access the business variable via [RESTAPI for BDM](https://documentation.bonitasoft.com/bonita/7.10/bdm-api). And to use variables or parameters in form, we have to use th RESTAPI, too.

- A business object can be read through [Engine Java API](https://documentation.bonitasoft.com/javadoc/api/7.10/index.html), we use these APIs to specify the DAO, and we can use DAO in Groovy to access business objects

- Handling multiple instances of a business object: click [here](https://documentation.bonitasoft.com/bonita/7.10/define-and-deploy-the-bdm)

- Tips of pre-defined methods(these are in the Groovy class): in the expression editor panel, the categories and corresponding functions are on the right side.
- If we change any script file, we need to deploy the program again.

- Quick note for BDP query: 
.../API/{API_name}/{resource_name}?p={page}&c={count}&o={order}&s={query}&f={filter_name}={filter_value}
   - From <https://documentation.bonitasoft.com/bonita/7.6/rest-api-overview> 