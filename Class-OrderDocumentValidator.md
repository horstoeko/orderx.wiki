## Summary

Class representing the document validator for incoming documents

## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(horstoeko\orderx\OrderDocument $document): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\orderx\OrderDocument | :x: |

### validateDocument

#### Summary

_Perform the validation of the document_

#### Signature

```php
public function validateDocument(): \ConstraintViolationListInterface
{
}

```

#### Returns

Returns a value of type __\ConstraintViolationListInterface__
