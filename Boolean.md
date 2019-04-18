## PHPJava\Kernel\Types\_Boolean
### Introduction
`_Boolean` class is provided APIs for emulating `Java`'s `boolean` on `PHPJava`.

### How to use
The class can be passing `boolean` type into Java if you want.
For an example as follows:

1. Write Java:
```java
class Test 
{
    public static void echoEnabled(boolean isEnabled)
    {
        if (isEnabled) {
            System.out.println("Excellent, This method is enabled.");
            return;
        }
        System.out.println("OMG, This method is disabled.");
    }
}
```

2. Compile Java:
```
$ javac -UTF8 /path/to/Test.java
```


3. Call the `echoEnabled` method as follows:

```php
<?php
use PHPJava\Core\JavaClass;
use PHPJava\Core\Stream\Reader\FileReader;
use PHPJava\Kernel\Types\_Boolean;

(new JavaClass(new FileReader('/path/to/Test.class')))
    ->getInvoker()
    ->getStatic()
    ->getMethods()
    ->call(
        'echoEnabled',
        new _Boolean(true)
    );
```

4. Get the result
```
$ php /path/to/Test.php
Excellent, This method is enabled.
```

5. In pass parameter is `false` then result is here:

```
$ php /path/to/Test.php
OMG, This method is disabled.
```

### Provided methods

#### Name

```php
public function __construct($value)
```

##### Introduction
Initiate a boolean type for Java.

##### Parameters

|Name|Type|Description|
|:-------------:|:-------------:|:-------------:|
| $value | mixed | Specify boolean value |


#### Name

```php
public function getValue()
```

##### Introduction
Return real value.

##### Parameters
No parameter.

#### Name

```php
public function getTypeNameInJava()
```

##### Introduction
Return type name in Java.

##### Parameters
No parameter.

#### Name

```php
public function getTypeNameInPHP()
```

##### Introduction
Return type name in PHP.

##### Parameters
No parameter.


#### Name

```php
public function __toString()
```

##### Introduction
Return stringified real value.

##### Parameters
No parameter.

