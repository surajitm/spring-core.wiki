# Using XML Config:

## Always add properties file in src/resources section.
  
## XML config:

```
    1)Add below tag in the xml file.
      Remember component scan will first happen and then property will be loaded. 

    <context:component-scan base-package="my.spring.component.property"></context:component-scan>
    <context:property-placeholder location="classpath:employee.properties"/>

    2)Use @Velue(${foo.name}) annotation to get the value:

    @Value("${employee.city}")
    private String city;     

```

# Java Config:

```
1)@PropertySource("classpath:employee.properties")
2)@Value(${foo.email})
```



