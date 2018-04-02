## Bean Scope:
  * scope refers to the bean life cycle.
  * How long does the bean live.
  * How many instances are created.
  * How is the bean shared.

## What is the default scope of all spring bean?
   * Singleton.

   ```
   # create single instance in memory
   # It is cached in memory.
   # For all request of bean we will return shared reference of the same bean.
   ``` 
## How we can set scope externally?

   ```
   <bean id="" class="" scope="singleton"/>
   ```
## Bean life cycle:
   ```
   1)Container started.
   2)Bean instantiated.
   3)Dependencies injected.
   4)Internal Spring Processing.
   5)Your custom init method. 
   6)Container shutdown
   7)Your custom destroy method. 
   ```

## Tips to create init and destroy method:

```
  # Access modifier:
  The method can have any access modifier (public, protected, private)

  # Return type:
  The method can have any return type. However, "void' is most commonly used. If you give a return type just note that you 
  will not be able to capture the return value. As a result, "void" is commonly used.

  # Method name:
  The method can have any method name.

  # Arguments:
  The method can not accept any arguments. The method should be no-arg.
```
## Implementation
  
```
<bean id="" class="" init-method="<custom-init-method>" destroy-method="<custom-destroy-method>"/>

```
## Special case with prototype scope:
  * For "prototype" scoped beans, Spring does not call the destroy method.In other words spring does not complete the full life cycle.

