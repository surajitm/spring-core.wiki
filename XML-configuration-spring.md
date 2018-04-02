## Development process:
   * Create interfaces and classes based on which type of dependency injection you want to use.
   * Configure bean in xml file.
   * Create Application Context.For XML we use ClassPathXmlApplicationContext.
   * Retrieve the bean from application context.
   * Use the bean to execute methods.
   * close the context.

   ```
         //create application context
	 ClassPathXmlApplicationContext context=new ClassPathXmlApplicationContext("beans.xml");
	 
	//retrieve the bean
	 BinarySearch search=context.getBean("binarySearchID", BinarySearch.class);
	 
	//use the bean execute methods
	 int arr[]={3,8,10,5,1};
	 
	 search.search(arr,5);
	// close the bean.
	context.close();

   ``` 
     

## Dependency Injection:

## Example: 