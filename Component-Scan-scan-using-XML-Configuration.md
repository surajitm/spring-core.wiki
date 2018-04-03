## Development Process
   * Enable component scan for spring config file.
   * Add @Component annotation to your java class
   * @Autowired the dependency object. 
   * Retrieve bean from spring container.

## what is @Component ?
```
It's a java annotation which is used to mark class as spring bean.
We can provide bean id using below syntax:
@Qualifier("beanId")
```
## No Qualified bean id with @Component?
```
For @Component always use default contructor if you have a arg-contructor.Otherwise it will show No Qualified bean id.
```

## What is default bean id for @component?
   * If you does not provide the bean id,then Default bean id will be used.If the class name is MergeSortService then default bean id will be "mergeSortService".

## What is @Autowired ?
```
Using @Autowired spring can inject dependency automatically.Spring will do a component scan to all the classes and find 
beans through @Component annotation.
```
## What are the @Autowired types?
```
1)Constructor Injection
2)Setter Injection
3)Field Injection

```

## @Autowired constructor injection:
   * [Constructor-injection](https://github.com/surajitm/spring-core/blob/master/src/main/java/my/spring/component/scan/BinarySearch.java)

## @Autowired setter injection:
     * [Setter-injection](https://github.com/surajitm/spring-core/blob/master/src/main/java/my/spring/component/scan/BinarySearch.java)

## @Autowired field injection:
    * [Field-injection](https://github.com/surajitm/spring-core/blob/master/src/main/java/my/spring/component/scan/BinarySearch.java)

## "expected single matching bean but found 2: QuickSortService,MergeSortService" - Why this bug occurred?
    how to fix the bug?
   * If there is a single implementation of the service interface, that will be injected by @Autowired.If there is two implementation found then we have to specify which one to inject.
   * To resolve this problem we need to use @Qualifier.  

## @Qualifier with constructor injection:{special syntax needed}

```
  @Autowired
  public BinarySearch(@Qualifier("quickSortId")SortService sortService) {
       this.sortService=sortService;
  }
```
   

## Introduced Java annotation config: Annotation is kind of meta data.
   * Reduces XML config.
   * Configure spring beans with annotation.

## XML configuration:
```
<context:component-scan base-package=""/>
```


