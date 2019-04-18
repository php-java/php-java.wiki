## PHPJava\Kernel\Types\_Char
### Introduction
`_Char` class is provided APIs for emulating `Java`'s `char` on `PHPJava`.
**This class not been determined of features.** 

### How to use
The class can be passing `char` type into Java if you want.
For an example as follows:

1. Write Java:
```java
class Test 
{
    public static void echo(byte[] text)
    {
        System.out.println(new String(text));
    }
}
```

2. Compile Java:
```
$ javac -UTF8 /path/to/Test.java
```


3. Call the `echo` method as follows:

```php
<?php
use PHPJava\Core\JavaClass;
use PHPJava\Core\Stream\Reader\FileReader;
use PHPJava\Kernel\Types\_Byte;

(new JavaClass(new FileReader('/path/to/Test.class')))
    ->getInvoker()
    ->getStatic()
    ->getMethods()
    ->call(
        'echo',
        array_map(
            function ($char) {
                return new _Char(ord($char));                
            },
            preg_split(
                '//',
                 "HelloWorld!", 
                 -1, 
                 PREG_SPLIT_NO_EMPTY
            )
        )
    );
```

4. Get the result
```
$ php /path/to/Test.php
HelloWorld!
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
| $value | mixed | Specify byte value |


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

