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

    ```
       ### Constructor Injection XML configuration:
    # Suppose we have a constructor like this:

    public BinarySearch(Sort sort,int searchValue) {
		this.sort=sort;
		this.searchValue=searchValue;
	}
   
    # XML configuration for Constructor Injection would be:

    <bean id="mergeSortId" class="my.spring.xml.config.CI.MergeSort"/>
    <bean id="binarySearchId" class="my.spring.xml.config.CI.BinarySearch">
      <constructor-arg ref="mergeSortId"/> <!-- injected the merge sort bean -->
      <constructor-arg value="5"/>
    </bean>
    ```
    ```
    ### Setter Injection XML configuration:
    # Suppose we have a setter method like this:

    public void setSortService(Sort sort){
	   this.sort=sort;
     }
  
     <bean id="mergeSortId" class="my.spring.xml.config.SI.MergeSort"/>
     <bean id="quickSortId" class="my.spring.xml.config.SI.QuickSort"/>
     <bean id="binarySearchId" class="my.spring.xml.config.SI.BinarySearch">
       <property name="sortService" ref="mergeSortId"/>
     </bean>
    ```
   
## Example: 
   * [XML Config](https://github.com/surajitm/spring-core/tree/master/src/main/java/my/spring/xml/config/CI)