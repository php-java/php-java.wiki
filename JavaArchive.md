## PHPJava\Core\JavaArchive
### Introduction
`JavaArchive` class is provided APIs for executing `.jar` file.

### How to use

For an example as follows:

```php
<?php
use PHPJava\Core\JavaArchive;

// You must pass parameters to entrypoint within the `execute` method.
// The `execute` method haven't default parameters.
(new JavaArchive('Test.jar'))
    ->execute([]);

// or
(new JavaArchive('Test.jar'))
    // Specify Test.class on JavaArchive
    ->getClassByName('Test')
    ->getInvoker()
    ->getStatic()
    ->getMethods()
    ->call(
        'main',
        []
    );
```

### Provided methods

#### Name

```php
public function __construct(string $jarFile, array $options = [])
```

##### Introduction
TBD

##### Parameters
No parameters.


#### Name

```php
public function __destruct()
```

##### Introduction
TBD

##### Parameters
No parameters.


#### Name

```php
public function execute(...$arguments)
```

##### Introduction
TBD

##### Parameters
No parameters.


#### Name

```php
public function __debugInfo()
```

##### Introduction
TBD

##### Parameters
No parameters.


#### Name

```php
public function getVersion(): ?string
```

##### Introduction
TBD

##### Parameters
No parameters.


#### Name

```php
public function getCreatedBy(): ?string
```

##### Introduction
TBD

##### Parameters
No parameters.


#### Name

```php
public function getEntryPointName(): ?string
```

##### Introduction
TBD

##### Parameters
No parameters.


#### Name

```php
public function getClassPaths(): array
```

##### Introduction
TBD

##### Parameters
No parameters.


#### Name

```php
public function getClasses(): array
```

##### Introduction
TBD

##### Parameters
No parameters.


#### Name

```php
public function getClassByName(string $name): JavaClassInterface
```

##### Introduction
TBD

##### Parameters
No parameters.