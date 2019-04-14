# Core
## PHPJava\Core\Stream\Reader\FileReader
### Introduction
`FileReader` class is provided APIs for reading pre-compiled `Java` class file.

### How to use
For an example as follows:

```php
$javaClass = new JavaClass(
    new FileReader('/path/to/File.class')
);

// or 

$javaClass = new JavaClass(
    new FileReader('/path/to/File')
);
```


### Provided methods

#### Name

```php
public function __construct(string $file)
```

##### Introduction
No introduction.

##### Parameters

|Name|Type|Description|
|:-------------:|:-------------:|:-------------:|
| $file | string | Specify file path which you want emulating Java class file. |

#### Name

```php
public function getBinaryReader(): BinaryReader
```

##### Introduction
Return an initiated BinaryReader instance. 

##### Parameters
No parameters.

#### Name

```php
public function getJavaPathName(): string
```

##### Introduction
Get a real Java class file name.

##### Parameters
No parameters.

#### Name

```php
public function getFileName(): string
```

##### Introduction
Get a real Java class file path.

##### Parameters
No parameters.

#### Name

```php
public function __toString(): string
```

##### Introduction
Get a real Java class file path.

##### Parameters
No parameters.

***

## PHPJava\Core\Stream\Reader\InlineReader
### Introduction
`InlineReader` class is provided APIs for reading pre-compiled `Java` class in inline.

### How to use
For an example as follows:

```php
$javaClass = new JavaClass(
    new InlineReader('File.class', pack('N', 0xCAFEBABE))
);

or
 
$javaClass = new JavaClass(
    new InlineReader('/path/to/TheFile.class', file_get_contents('/path/to/away/TheFile.class'))
);

```


### Provided methods

#### Name

```php
public function __construct(string $fileName, string $code)
```

##### Introduction
No introduction.

##### Parameters

|Name|Type|Description|
|:-------------:|:-------------:|:-------------:|
| $fileName | string | Specify virtual file name for Java class name. |
| $code | string | Specify raw Java class binary. |

#### Name

```php
public function getBinaryReader(): BinaryReader
```

##### Introduction
Return an initiated BinaryReader instance. 

##### Parameters
No parameters.

#### Name

```php
public function getJavaPathName(): string
```

##### Introduction
Get a real Java class file name.

##### Parameters
No parameters.

#### Name

```php
public function getFileName(): string
```

##### Introduction
Get a real Java class file path.

##### Parameters
No parameters.

#### Name

```php
public function __toString(): string
```

##### Introduction
Get a real Java class file path.

##### Parameters
No parameters.

***

## PHPJava\Core\JavaClass
### Introduction
`JavaClass` class is provided APIs for reading `Java` class which implemented `PHPJava\Core\Stream\Reader\ReaderInterface`.

### How to use
TBD

### Provided methods

#### Name

```php
public function __construct(ReaderInterface $reader, array $options = [])
```

##### Introduction
TBD

##### Parameters
TBD

#### Name

```php
public function getOptions(): array
```

##### Introduction
TBD

##### Parameters
TBD

#### Name

```php
public function getClassName(bool $shortName = false): string
```

##### Introduction
TBD

##### Parameters
TBD

#### Name

```php
public function getInnerClasses(): array
```

##### Introduction
TBD

##### Parameters
TBD

#### Name

```php
public function getFields(): array
```

##### Introduction
TBD

##### Parameters
TBD

#### Name

```php
public function getMethods(): array
```

##### Introduction
TBD

##### Parameters
TBD

#### Name

```php
public function getInvoker(): JavaClassInvoker
```

##### Introduction
TBD

##### Parameters
TBD

#### Name

```php
public function appendDebug($log)
```

##### Introduction
TBD

##### Parameters
TBD

#### Name

```php
public function hasParentClass(): bool
```

##### Introduction
TBD

##### Parameters
TBD

#### Name

```php
public function setParentClass(JavaClass $class): self
```

##### Introduction
TBD

##### Parameters
TBD

#### Name

```php
public function getParentClass(): JavaClass
```

##### Introduction
TBD

##### Parameters
TBD

#### Name

```php
public function getSuperClass()
```

##### Introduction
TBD

##### Parameters
TBD

#### Name

```php
public function debug(): void
```

##### Introduction
TBD

##### Parameters
TBD

***

## PHPJava\Core\JavaArchive
### Introduction
`JavaArchive` class is provided APIs for executing `.jar` file.

### How to use
TBD

### Provided methods
TBD

## PHPJava\Core\JVM\Parameters\GlobalOptions
### Introduction
`GlobalOptions` class is provided APIs for changing behavior settings to execute `PHPJava`.

### How to use
TBD

### Provided methods
TBD

***

# Types
## PHPJava\Kernel\Types\_Boolean
### Introduction
`_Boolean` class is provided APIs for emulating `Java`'s `boolean` on `PHPJava`.

### How to use
TBD

### Provided methods
TBD

***

## PHPJava\Kernel\Types\_Byte
### Introduction
`_Byte` class is provided APIs for emulating `Java`'s `byte` on `PHPJava`.

### How to use
TBD

### Provided methods
TBD

***

## PHPJava\Kernel\Types\_Char
### Introduction
`_Char` class is provided APIs for emulating `Java`'s `char` on `PHPJava`.

### How to use
TBD

### Provided methods
TBD

***

## PHPJava\Kernel\Types\_Double
### Introduction
`_Double` class is provided APIs for emulating `Java`'s `double` on `PHPJava`.

### How to use
TBD

### Provided methods
TBD

***

## PHPJava\Kernel\Types\_Float
### Introduction
`_Float` class is provided APIs for emulating `Java`'s `float` on `PHPJava`.

### How to use
TBD

### Provided methods
TBD

***

## PHPJava\Kernel\Types\_Int
### Introduction
`_Int` class is provided APIs for emulating `Java`'s `int` on `PHPJava`.

### How to use
TBD

### Provided methods
TBD

***

## PHPJava\Kernel\Types\_Long
### Introduction
`_Long` class is provided APIs for emulating `Java`'s `long` on `PHPJava`.

### How to use
TBD

### Provided methods
TBD

***

## PHPJava\Kernel\Types\_Short
### Introduction
`_Short` class is provided APIs for emulating `Java`'s `short` on `PHPJava`.

### How to use
TBD

### Provided methods
TBD

***

## PHPJava\Kernel\Types\_Array\Generator
### Introduction
`Generator` class is provided APIs for generating an array with specified `Java`'s type by `PHPJava`.

### How to use
TBD

### Provided methods
TBD

***

# Utilities
## PHPJava\Utilities\TypeResolver
### Introduction
`TypeResolver` class is provided APIs for resolving `Java`'s signature, converting types to PHP to Java and vice versa.

### How to use
TBD

### Provided methods
TBD

***

## PHPJava\Utilities\Formatter
### Introduction
`Formatter` class is provided APIs for formatting method names, parameter names and so on.

### How to use
TBD

### Provided methods
TBD

