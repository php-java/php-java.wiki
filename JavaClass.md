## PHPJava\Core\JavaClass
### Introduction
`JavaClass` class is provided APIs for reading `Java` class which implemented `PHPJava\Core\Stream\Reader\ReaderInterface`.

### How to use
For an example as follows:

1. Write Java:
```java
class HelloWorld 
{
    public static void main(String[] args)
    {
        System.out.println(args[0]);
    }
}
```

2. Compile Java:
```
$ javac -UTF8 /path/to/HelloWorld.java
```

3. Call the main method as follows:

```php
<?php
use PHPJava\Core\JavaClass;
use PHPJava\Core\Stream\Reader\FileReader;

(new JavaClass(new FileReader('/path/to/HelloWorld.class')))
    ->getInvoker()
    ->getStatic()
    ->getMethods()
    ->call(
        'main',
        ["Hello World!"]
    );
```

4. Get the result
```
$ php /path/to/HelloWorld.php
Hello World!
```

### Provided methods

#### Name

```php
public function __construct(ReaderInterface $reader, array $options = [])
```

##### Introduction
Initiate a Java Class.

##### Parameters
|Name|Type|Description|
|:-------------:|:-------------:|:-------------:|
| $reader | ReaderInterface | Specify reader as such as `FileReader` or `InlineReader` |
| $options | array | Set JavaClass runtime options. |

#### Name

```php
public function getOptions(): array
```

##### Introduction
Return set runtime options on a JavaClass.

##### Parameters
No parameters.

#### Name

```php
public function getClassName(bool $shortName = false): string
```

##### Introduction
Return running Java's class name.

##### Parameters
|Name|Type|Description|
|:-------------:|:-------------:|:-------------:|
| $shortName | bool | Specify to return value which fully qualified class name or short name. (NOTE: Fully qualified return value is including `$` if it is a inner class) |

#### Name

```php
public function getInnerClasses(): array
```

##### Introduction
Return included inner classes in JavaClass.

##### Parameters
No parameter.

#### Name

```php
public function getFields(): array
```

##### Introduction
Return specified fields in JavaClass.

##### Parameters
No parameter.

#### Name

```php
public function getMethods(): array
```

##### Introduction
Return specified methods in JavaClass.

##### Parameters
No parameter.

#### Name

```php
public function getInvoker(): JavaClassInvoker
```

##### Introduction
Return an `Invoker` which is caller for JavaClass's method.

##### Parameters
No parameter.

#### Name

```php
public function appendDebug(mixed $log): void
```

##### Introduction
Append one line trace. Maybe, you do not use this method.

##### Parameters
|Name|Type|Description|
|:-------------:|:-------------:|:-------------:|
| $log | mixed | Specify a log |


#### Name

```php
public function hasParentClass(): bool
```

##### Introduction
Check the JavaClass's parent class.

##### Parameters
No parameter.

#### Name

```php
public function setParentClass(JavaClass $class): JavaClass
```

##### Introduction
Set parent class.

##### Parameters
|Name|Type|Description|
|:-------------:|:-------------:|:-------------:|
| $class | JavaClass | Specify JavaClass |

#### Name

```php
public function getParentClass(): JavaClass
```

##### Introduction
Return parent class.

##### Parameters
No parameter.

#### Name

```php
public function getSuperClass()
```

##### Introduction
No feature.

##### Parameters
No feature.

#### Name

```php
public function debug(): void
```

##### Introduction
Output debug trace.

##### Parameters
No parameter.
