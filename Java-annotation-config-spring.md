#  !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!No NEED OF XML CONFIG!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

## Creating a java configuration using @ComponentScan
  * Use @Configuration to mark the class that it is a configuration class.
  * Use @ComponentScan to scan all the component class. 

```
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan("my.spring.java.config")
public class AlgoConfig {

}
``` 
## How to define bean in configuration class-
```

@Configuration
//@ComponentScan("my.spring.java.config.bean")
public class Config {

	/* REMEMBER:
	 * Method name is going to be the bean id.
	 */
	
	@Bean
	public Sort mergeSort(){
		return new MergeSort();
	}
	
	@Bean
	public Sort quickSortId(){
		return new QuickSort();
	}
	
	@Bean
	public BinarySearch binarySearchId(){
		return new BinarySearch(quickSortId());
	}
}
```

## Development Process
   * Define the method to expose bean.
   * Inject bean dependencies.
   * Read spring java configuration class.
   * Retrieve bean from spring container.


## Dependency Injection
   * [@Autowired](https://github.com/surajitm/spring-core/wiki/Component-Scan-scan-using-XML-Configuration)