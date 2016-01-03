# Example usage of gab-validate

To validate a String:

```java
            Validate.defineString("HelloWorld").testEqualsNoCase("hELLOwORLD")
                    .throwExceptionOnFailedValidation().validate();
```

```java
            boolean retVal = Validate.defineString("HelloWorld").testEqualsNoCase("hELLOwORLD").validate();
```