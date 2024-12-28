## Summary

Class representing the document reader for incoming XML-Documents with<br/>XML data in BASIC-, COMFORT- and EXTENDED profile

## Methods

### setBinaryDataDirectory

#### Summary

_Set the directory where the attached binary data from<br/>additional referenced documents are temporary stored_

#### Signature

```php
public function setBinaryDataDirectory(string $binarydatadirectory): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| binarydatadirectory | string | :x: |

#### Returns

Returns a value of type __\OrderDocumentReader__

### readAndGuessFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Guess the profile type of a xml file_

#### Signature

```php
public static function readAndGuessFromFile(string $xmlfilename): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlfilename | string | :x: | The filename to read invoice data from

#### Returns

Returns a value of type __\OrderDocumentReader__

### readAndGuessFromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Guess the profile type of the readden xml document_

#### Signature

```php
public static function readAndGuessFromContent(string $xmlcontent): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlcontent | string | :x: | The XML content as a string to read the invoice data from

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentInformation

#### Summary

_Get main information about this document_

#### Signature

```php
public function getDocumentInformation(
  ?string $documentNo,
  ?string $documentTypeCode,
  ?DateTime $documentDate,
  ?string $documentCurrency,
  ?string $documentName,
  ?string $documentLanguageId,
  ?DateTime $documentEffectiveSpecifiedPeriod,
  ?string $documentPurposeCode,
  ?string $documentRequestedResponseTypeCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentNo | string | :heavy_check_mark: | <br/>An identifier of a referenced purchase order, issued by the Buyer.
| documentTypeCode | string | :heavy_check_mark: | <br/>A code specifying the functional type of the Order<br/>Commercial orders and credit notes are defined according the entries in UNTDID 1001<br/>Other entries of UNTDID 1001  with specific orders may be used if applicable.<br/> - 220 for Order<br/> - 230 for Order Change<br/> - 231 for Order Response
| documentDate | DateTime | :heavy_check_mark: | <br/>The date when the document was issued by the buyer
| documentCurrency | string | :heavy_check_mark: | <br/>The code for the order currency
| documentName | string | :heavy_check_mark: | <br/>The document type (free text)
| documentLanguageId | string | :heavy_check_mark: | <br/>A unique identifier for a language used in this exchanged document
| documentEffectiveSpecifiedPeriod | DateTime | :heavy_check_mark: | <br/>The specified period within which this exchanged document is effective
| documentPurposeCode | string | :heavy_check_mark: | <br/>The purpose, expressed as text, of this exchanged document<br/>-  7 : Duplicate<br/>-  9 : Original<br/>- 35 : Retransmission
| documentRequestedResponseTypeCode | string | :heavy_check_mark: | <br/>Response requested for this exchanged document. Value = AC to request an Order_Response<br/>Value = AC to request an Order_Response

#### Returns

Returns a value of type __\OrderDocumentReader__

### getIsDocumentCopy

#### Summary

_Read copy indicator_

#### Signature

```php
public function getIsDocumentCopy(?bool $copyindicator): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| copyindicator | bool | :heavy_check_mark: | <br/>Returns true if this document is a copy from the original document

#### Returns

Returns a value of type __\OrderDocumentReader__

### getIsTestDocument

#### Summary

_Read a test document indicator_

#### Signature

```php
public function getIsTestDocument(?bool $testdocumentindicator): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| testdocumentindicator | bool | :heavy_check_mark: | <br/>Returns true if this document is only for test purposes

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentNote

#### Summary

_Set the intérnal note pointer to the first document note<br/>It will return false if there is no note on the first position_

#### Signature

```php
public function firstDocumentNote(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentNote

#### Summary

_Set the intérnal note pointer to the next document note._

_It will return false if there isn't one more document note_

#### Signature

```php
public function nextDocumentNote(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentNote

#### Summary

_Retrieve the document note. You have to check first if there is a note using<br/>the firstDocumentNote/nextDocumentNote methods_

#### Signature

```php
public function getDocumentNote(?array $content, ?string $subjectCode, ?string $contentCode): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | array | :heavy_check_mark: | <br/>Note content
| subjectCode | string | :heavy_check_mark: | <br/>Subject code. To be chosen from the entries in UNTDID 4451
| contentCode | string | :heavy_check_mark: | <br/>Content code. To be chosen from the entries in UNTDID xxx

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentSummation

#### Summary

_Get the document money summation_

#### Signature

```php
public function getDocumentSummation(
  ?float $lineTotalAmount,
  ?float $grandTotalAmount,
  ?float $chargeTotalAmount,
  ?float $allowanceTotalAmount,
  ?float $taxBasisTotalAmount,
  ?float $taxTotalAmount,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineTotalAmount | float | :heavy_check_mark: | Sum of the net amounts of all prder items<br/>Sum of all order line net amounts in the<br/>order.
| grandTotalAmount | float | :heavy_check_mark: | Total order amount including sales tax<br/>The total amount of the order with<br/>VAT.
| chargeTotalAmount | float | :heavy_check_mark: | Sum of the surcharges at document level<br/>Sum of all charges on document level in<br/>the order.
| allowanceTotalAmount | float | :heavy_check_mark: | Sum of the discounts at document level<br/>Sum of all allowances on document level in the order.
| taxBasisTotalAmount | float | :heavy_check_mark: | Total order amount excluding sales tax<br/>The total amount of the order without<br/>VAT.
| taxTotalAmount | float | :heavy_check_mark: | Total amount of the order tax, Total tax amount in the booking currency<br/>The total VAT amount for the order.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerReference

#### Summary

_Get the identifier defined by the Buyer (e.g. contact ID, department, office id, project code)._

#### Signature

```php
public function getDocumentBuyerReference(?string $buyerreference): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerreference | string | :heavy_check_mark: | <br/>An identifier assigned by the Buyer used for internal routing purposes

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentSeller

#### Summary

_Get detailed information about the seller (=service provider)_

#### Signature

```php
public function getDocumentSeller(?string $name, ?array $id, ?string $description): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The full formal name by which the party is registered in the national registry of<br/>legal entities or as a Taxable person or otherwise trades as a person or persons.
| id | array | :heavy_check_mark: | <br/>An identification of the Party. The identification scheme identifier of the Party identifier.
| description | string | :heavy_check_mark: | <br/>Additional legal information relevant for the Paety.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentSellerGlobalId

#### Summary

_Get global identifiers of the seller._

#### Signature

```php
public function getDocumentSellerGlobalId(?array $globalID): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the sellers global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentSellerTaxRegistration

#### Summary

_Get detailed information on the seller's tax information._

#### Signature

```php
public function getDocumentSellerTaxRegistration(?array $taxreg): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of sales tax identification numbers of the seller indexed by Scheme identifier (e.g.: __FC__ for _Tax number of the seller_ and __VA__<br/>for _Sales tax identification number of the seller_)

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentSellerAddress

#### Summary

_Get the address of seller trade party_

#### Signature

```php
public function getDocumentSellerAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?string $subdivision,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the sellers address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the seller's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the seller's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>The identifier for an addressable group of properties according to the relevant postal service.
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the seller's address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”<br/>If no tax representative is specified, this is the country where VAT is liable. The lists of valid countries<br/>are registered with the EN ISO 3166-1 Maintenance agency, “Codes for the representation of names of countries<br/>and their subdivisions”.
| subdivision | string | :heavy_check_mark: | <br/>The subdivision of a country.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentSellerLegalOrganisation

#### Summary

_Get the legal organisation of seller trade party_

#### Signature

```php
public function getDocumentSellerLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>seller as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer and seller
| legalorgtype | string | :heavy_check_mark: | <br/>The identification scheme identifier of the Seller legal registration identifier.<br/>If used, the identification scheme identifier shall be chosen from the entries of the list published<br/>by the ISO/IEC 6523 maintenance agency.
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the seller is known, if different from the seller's name (also known as<br/>the company name). Note: This may be used if different from the seller's name.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentSellerContact

#### Summary

_Seek to the first seller contact of the document._

_Returns true if a first seller contact is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentSellerContact_

#### Signature

```php
public function firstDocumentSellerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerContact

#### Summary

_Seek to the next available first seller contact of the document._

_Returns true if another seller contact is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentSellerContact_

#### Signature

```php
public function nextDocumentSellerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerContact

#### Summary

_Get detailed information on the seller's contact person_

#### Signature

```php
public function getDocumentSellerContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
  ?string $contacttypecode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>A phone number for the contact point.
| contactfaxno | string | :heavy_check_mark: | <br/>A fax number for the contact point.
| contactemailadd | string | :heavy_check_mark: | <br/>An e-mail address for the contact point.
| contacttypecode | string | :heavy_check_mark: | <br/>The code specifying the type of trade contact. To be chosen from the entries in UNTDID 3139

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentSellerElectronicAddress

#### Summary

_Set the universal communication info for the seller_

#### Signature

```php
public function getDocumentSellerElectronicAddress(?string $uriType, ?string $uriId): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriType | string | :heavy_check_mark: | <br/>Identifies the electronic address to which the application level response to the order may be delivered.
| uriId | string | :heavy_check_mark: | <br/>The identification scheme identifier of the electronic address. The scheme identifier shall be chosen<br/>from a list to be maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyer

#### Summary

_Get information about the Buyer._

#### Signature

```php
public function getDocumentBuyer(?string $name, ?array $id, ?string $description): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The full formal name by which the party is registered in the national registry of<br/>legal entities or as a Taxable person or otherwise trades as a person or persons.
| id | array | :heavy_check_mark: | <br/>An identification of the Party. The identification scheme identifier of the Party identifier.
| description | string | :heavy_check_mark: | <br/>Additional legal information relevant for the Paety.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerGlobalId

#### Summary

_Get global identifier of the buyer._

#### Signature

```php
public function getDocumentBuyerGlobalId(?array $globalID): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the sellers global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerTaxRegistration

#### Summary

_Get detailed information on the buyer's tax information._

#### Signature

```php
public function getDocumentBuyerTaxRegistration(?array $taxreg): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of sales tax identification numbers of the seller indexed by Scheme identifier (e.g.: __FC__ for _Tax number of the seller_ and __VA__<br/>for _Sales tax identification number of the seller_)

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerAddress

#### Summary

_Get the address of buyer trade party_

#### Signature

```php
public function getDocumentBuyerAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?string $subdivision,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the buyers address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the buyers address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the buyers address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>The identifier for an addressable group of properties according to the relevant postal service.
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the buyers address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | <br/>The subdivision of a country.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerLegalOrganisation

#### Summary

_Get the legal organisation of buyer trade party_

#### Signature

```php
public function getDocumentBuyerLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>buyer as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer and buyer
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal<br/>registration of the buyer. If the identification scheme is used, it must be selected from<br/>ISO/IEC 6523 list
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the buyer is known, if different from the buyers name<br/>(also known as the company name)

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentBuyerContact

#### Summary

_Seek to the first buyer contact of the document._

_Returns true if a first buyer contact is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentBuyerContact_

#### Signature

```php
public function firstDocumentBuyerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerContact

#### Summary

_Seek to the next available first Buyer contact of the document._

_Returns true if another Buyer contact is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentBuyerContact_

#### Signature

```php
public function nextDocumentBuyerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerContact

#### Summary

_Get detailed information on the buyer's contact person_

#### Signature

```php
public function getDocumentBuyerContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
  ?string $contacttypecode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>A phone number for the contact point.
| contactfaxno | string | :heavy_check_mark: | <br/>A fax number for the contact point.
| contactemailadd | string | :heavy_check_mark: | <br/>An e-mail address for the contact point.
| contacttypecode | string | :heavy_check_mark: | <br/>The code specifying the type of trade contact. To be chosen from the entries in UNTDID 3139

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerElectronicAddress

#### Summary

_Set the universal communication info for the buyer_

#### Signature

```php
public function getDocumentBuyerElectronicAddress(?string $uriType, ?string $uriId): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriType | string | :heavy_check_mark: | <br/>Identifies the electronic address to which the application level response to the order may be delivered.
| uriId | string | :heavy_check_mark: | <br/>The identification scheme identifier of the electronic address. The scheme identifier shall be chosen<br/>from a list to be maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerRequisitioner

#### Summary

_Detailed information about the party who raises the Order originally on behalf of the Buyer_

#### Signature

```php
public function getDocumentBuyerRequisitioner(?string $name, ?array $id, ?string $description): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The full formal name by which the party is registered in the national registry of<br/>legal entities or as a Taxable person or otherwise trades as a person or persons.
| id | array | :heavy_check_mark: | <br/>An identification of the Party. The identification scheme identifier of the Party identifier.
| description | string | :heavy_check_mark: | <br/>Additional legal information relevant for the Paety.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerRequisitionerGlobalId

#### Summary

_Get global id's for the party who raises the Order originally on behalf of the buyer requisitioner_

#### Signature

```php
public function getDocumentBuyerRequisitionerGlobalId(?array $globalID): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the sellers global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerRequisitionerTaxRegistration

#### Summary

_Get detailed information on the buyer requisitioner's tax information._

#### Signature

```php
public function getDocumentBuyerRequisitionerTaxRegistration(?array $taxreg): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of sales tax identification numbers of the seller indexed by Scheme identifier (e.g.: __FC__ for _Tax number of the seller_ and __VA__<br/>for _Sales tax identification number of the seller_)

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerRequisitionerAddress

#### Summary

_Get the address of buyer requisitioner's trade party_

#### Signature

```php
public function getDocumentBuyerRequisitionerAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?string $subdivision,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the buyer requisitioners address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the buyer requisitioners address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the buyer requisitioners address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>The identifier for an addressable group of properties according to the relevant postal service.
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the buyer requisitioners address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | <br/>The subdivision of a country.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerRequisitionerLegalOrganisation

#### Summary

_Get the legal organisation of buyer requisitioner trade party_

#### Signature

```php
public function getDocumentBuyerRequisitionerLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>buyer requisitioner as a legal entity or legal person.
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal<br/>registration of the buyer requisitioner. If the identification scheme is used, it must be selected from<br/>ISO/IEC 6523 list
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the buyer requisitioner is known, if different from the buyer requisitioners name<br/>(also known as the company name)

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentBuyerRequisitionerContact

#### Summary

_Seek to the first buyer requisitioner's contact of the document._

_Returns true if a first buyer contact is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentBuyerContact_

#### Signature

```php
public function firstDocumentBuyerRequisitionerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerRequisitionerContact

#### Summary

_Seek to the next available first Buyer requisitioner's contact of the document._

_Returns true if another Buyer contact is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentBuyerContact_

#### Signature

```php
public function nextDocumentBuyerRequisitionerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerRequisitionerContact

#### Summary

_Get detailed information on the buyer requisitioner's contact person_

#### Signature

```php
public function getDocumentBuyerRequisitionerContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
  ?string $contacttypecode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>A phone number for the contact point.
| contactfaxno | string | :heavy_check_mark: | <br/>A fax number for the contact point.
| contactemailadd | string | :heavy_check_mark: | <br/>An e-mail address for the contact point.
| contacttypecode | string | :heavy_check_mark: | <br/>The code specifying the type of trade contact. To be chosen from the entries in UNTDID 3139

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerRequisitionerElectronicAddress

#### Summary

_Get the universal communication info for the buyer requisitioner_

#### Signature

```php
public function getDocumentBuyerRequisitionerElectronicAddress(
  ?string $uriType,
  ?string $uriId,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriType | string | :heavy_check_mark: | <br/>Identifies the electronic address to which the application level response to the order may be delivered.
| uriId | string | :heavy_check_mark: | <br/>The identification scheme identifier of the electronic address. The scheme identifier shall be chosen<br/>from a list to be maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentDeliveryTerms

#### Summary

_Get information on the delivery conditions_

#### Signature

```php
public function getDocumentDeliveryTerms(
  ?string $code,
  ?string $description,
  ?string $functionCode,
  ?string $relevantTradeLocationId,
  ?string $relevantTradeLocationName,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| code | string | :heavy_check_mark: | <br/>The code specifying the type of delivery for these trade delivery terms. To be chosen from the entries<br/>in UNTDID 4053 + INCOTERMS List<br/>- 1 : Delivery arranged by the supplier (Indicates that the supplier will arrange delivery of the goods).<br/>- 2 : Delivery arranged by logistic service provider (Code indicating that the logistic service provider has arranged the delivery of goods).<br/>- CFR : Cost and Freight (insert named port of destination)<br/>- CIF : Cost, Insurance and Freight (insert named port of destination)<br/>- CIP : Carriage and Insurance Paid to (insert named place of destination)<br/>- CPT : Carriage Paid To (insert named place of destination)<br/>- DAP : Delivered At Place (insert named place of destination)<br/>- DAT : Delivered At Terminal (insert named terminal at port or place of destination)<br/>- DDP : Delivered Duty Paid (insert named place of destination)<br/>- EXW : Ex Works (insert named place of delivery)<br/>- FAS : Free Alongside Ship (insert named port of shipment)<br/>- FCA : Free Carrier (insert named place of delivery)<br/>- FOB : Free On Board (insert named port of shipment)
| description | string | :heavy_check_mark: | <br/>A textual description of these trade delivery terms
| functionCode | string | :heavy_check_mark: | <br/>A code specifying a function of these trade delivery terms (Pick up,or delivered) To be chosen from the entries<br/>in UNTDID 4055
| relevantTradeLocationId | string | :heavy_check_mark: | <br/>The unique identifier of a country location used or referenced in trade.
| relevantTradeLocationName | string | :heavy_check_mark: | <br/>The name, expressed as text, of this location used or referenced in trade.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentSellerOrderReferencedDocument

#### Summary

_Get details of the associated order confirmation_

#### Signature

```php
public function getDocumentSellerOrderReferencedDocument(
  ?string $sellerOrderRefId,
  ?DateTime $sellerOrderRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| sellerOrderRefId | string | :heavy_check_mark: | <br/>An identifier of a referenced Sales order, issued by the Seller
| sellerOrderRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Sales Order.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBuyerOrderReferencedDocument

#### Summary

_Get details of the related buyer order_

#### Signature

```php
public function getDocumentBuyerOrderReferencedDocument(
  ?string $buyerOrderRefId,
  ?DateTime $buyerOrderRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerOrderRefId | string | :heavy_check_mark: | <br/>An identifier of a referenced purchase order, issued by the Buyer.
| buyerOrderRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Buyer Order.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentQuotationReferencedDocument

#### Summary

_Get details of the related quotation_

#### Signature

```php
public function getDocumentQuotationReferencedDocument(
  ?string $quotationRefId,
  ?DateTime $quotationRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| quotationRefId | string | :heavy_check_mark: | <br/>An Identifier of a Quotation, issued by the Seller.
| quotationRefDate | DateTime | :heavy_check_mark: | <br/>Date of order

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentContractReferencedDocument

#### Summary

_Get details of the associated contract. The contract identifier should be unique in the context<br/>of the specific trading relationship and for a defined time period._

#### Signature

```php
public function getDocumentContractReferencedDocument(
  ?string $contractRefId,
  ?DateTime $contractRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contractRefId | string | :heavy_check_mark: | <br/>The identification of a contract.
| contractRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Contract.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentRequisitionReferencedDocument

#### Summary

_Get details of a Requisition Document, issued by the Buyer or the Buyer Requisitioner_

#### Signature

```php
public function getDocumentRequisitionReferencedDocument(
  ?string $requisitionRefId,
  ?DateTime $requisitionRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| requisitionRefId | string | :heavy_check_mark: | <br/>The identification of a Requisition Document, issued by the Buyer or the Buyer Requisitioner.
| requisitionRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Requisition.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentAdditionalReferencedDocument

#### Summary

_Set the intérnal additional ref. documents pointer to the first position. This method will return false if there is no<br/>additional ref. document. This method should be used together with __OrderDocumentReader::getDocumentAdditionalReferencedDocument___

#### Signature

```php
public function firstDocumentAdditionalReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentAdditionalReferencedDocument

#### Summary

_Set the intérnal additional ref. documents pointer to the next position. This method will return false if there is no more<br/>additional ref. document. This method should be used together with __OrderDocumentReader::getDocumentAdditionalReferencedDocument___

#### Signature

```php
public function nextDocumentAdditionalReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentAdditionalReferencedDocument

#### Summary

_Add an information about additional supporting documents substantiating the claims made in the order._

_The additional supporting documents can be used for both referencing a document number which is expected to be<br/>known by the receiver, an external document (referenced by a URL) or as an embedded document (such as a time<br/>report in pdf). The option to link to an external document will be needed, for example in the case of large<br/>attachments and/or when sensitive information, e.g. person-related services, has to be separated from the order itself.<br/><br/>This method should be used together witd __OrderDocumentReader::firstDocumentAdditionalReferencedDocument__ and<br/>__OrderDocumentReader::nextDocumentAdditionalReferencedDocument___

#### Signature

```php
public function getDocumentAdditionalReferencedDocument(
  ?string $additionalRefTypeCode,
  ?string $additionalRefId,
  ?string $additionalRefURIID,
  ?string $additionalRefName,
  ?string $additionalRefRefTypeCode,
  ?DateTime $additionalRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| additionalRefTypeCode | string | :heavy_check_mark: | <br/>Type of referenced document (See codelist UNTDID 1001)<br/> - Code 916 "reference paper" is used to reference the identification of the document on which the invoice is based<br/> - Code 50 "Price / sales catalog response" is used to reference the tender or the lot<br/> - Code 130 "invoice data sheet" is used to reference an identifier for an object specified by the seller.
| additionalRefId | string | :heavy_check_mark: | <br/>The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for<br/>an object on which the invoice is based, or an identifier of the document on which the invoice is based.
| additionalRefURIID | string | :heavy_check_mark: | <br/>The Uniform Resource Locator (URL) at which the external document is available. A means of finding the resource<br/>including the primary access method intended for it, e.g. http: // or ftp: //. The location of the external document<br/>must be used if the buyer needs additional information to support the amounts billed. External documents are not part<br/>of the invoice. Access to external documents can involve certain risks.
| additionalRefName | string | :heavy_check_mark: | <br/>A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| additionalRefRefTypeCode | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the<br/>recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected<br/>from UNTDID 1153 in accordance with the code list entries.
| additionalRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Additional Document.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentAdditionalReferencedDocumentBinaryData

#### Summary

_Get the binary data from the current additional document. You have to<br/>specify $binarydatadirectory-Property using the __setBinaryDataDirectory__ method._

_This method should be used together witd __OrderDocumentReader::firstDocumentAdditionalReferencedDocument__ and<br/>__OrderDocumentReader::nextDocumentAdditionalReferencedDocument___

#### Signature

```php
public function getDocumentAdditionalReferencedDocumentBinaryData(?string $binarydatafilename): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| binarydatafilename | string | :heavy_check_mark: | <br/>The fuill-qualified filename where the data where stored. If no binary data are<br/>available, this value will be empty

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentBlanketOrderReferencedDocument

#### Summary

_Get details of a blanket order referenced document_

#### Signature

```php
public function getDocumentBlanketOrderReferencedDocument(
  ?string $blanketOrderRefId,
  ?DateTime $blanketOrderRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| blanketOrderRefId | string | :heavy_check_mark: | <br/>The identification of a Blanket Order, issued by the Buyer or the Buyer Requisitioner.
| blanketOrderRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Blanket Order.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPreviousOrderChangeReferencedDocument

#### Summary

_Get details of a the Previous Order Change Document, issued by the Buyer or the Buyer Requisitioner._

#### Signature

```php
public function getDocumentPreviousOrderChangeReferencedDocument(
  ?string $prevOrderChangeRefId,
  ?DateTime $prevOrderChangeRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| prevOrderChangeRefId | string | :heavy_check_mark: | <br/>The identification of a the Previous Order Change Document, issued by the Buyer or the Buyer Requisitioner.
| prevOrderChangeRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Previous Order Change.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPreviousOrderResponseReferencedDocument

#### Summary

_Set details of a the Previous Order Response Document, issued by the Seller._

#### Signature

```php
public function getDocumentPreviousOrderResponseReferencedDocument(
  ?string $prevOrderResponseRefId,
  ?DateTime $prevOrderResponseRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| prevOrderResponseRefId | string | :heavy_check_mark: | <br/>The identification of a the Previous Order Response Document, issued by the Seller.
| prevOrderResponseRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Previous Order Response.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentProcuringProject

#### Summary

_Set the procuring project specified for this header trade agreement._

#### Signature

```php
public function getDocumentProcuringProject(
  ?string $procuringProjectId,
  ?string $procuringProjectName,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| procuringProjectId | string | :heavy_check_mark: | <br/>The unique identifier of this procuring project.
| procuringProjectName | string | :heavy_check_mark: | <br/>The name of this procuring project.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentUltimateCustomerOrderReferencedDocument

#### Summary

_Seek to the first ultimate customer order referenced document (on document-level)<br/>If an applicable document exists, this function will return true, otherwise false_

#### Signature

```php
public function firstDocumentUltimateCustomerOrderReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentUltimateCustomerOrderReferencedDocument

#### Summary

_Seek to the next ultimate customer order referenced document (on document-level)<br/>If another applicable document exists, this function will return true, otherwise false_

#### Signature

```php
public function nextDocumentUltimateCustomerOrderReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentUltimateCustomerOrderReferencedDocument

#### Summary

_Set the ultimate customer order referenced document (on document level)_

#### Signature

```php
public function getDocumentUltimateCustomerOrderReferencedDocument(
  ?string $ultimateCustomerOrderRefId,
  ?DateTime $ultimateCustomerOrderRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| ultimateCustomerOrderRefId | string | :heavy_check_mark: | <br/>Ultimate Customer Order Referenced Doc ID applied to this line
| ultimateCustomerOrderRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this Ultimate Customer Order Referenced Doc.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentShipTo

#### Summary

_Set information about the Ship-To-Party<br/>The Ship-To-Party provides information about where and when the goods and services ordered are delivered._

#### Signature

```php
public function getDocumentShipTo(?string $name, ?array $id, ?string $description): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The name of the party to which the goods and services are delivered.
| id | array | :heavy_check_mark: | <br/>An identification of the Party.<br/>If no scheme is specified, it should be known by Buyer and Seller, e.g. a previously exchanged Buyer or Seller assigned identifier.<br/>If used, the identification scheme shall be chosen from the entries of the list published by the ISO/IEC 6523 maintenance agency.
| description | string | :heavy_check_mark: | <br/>Additional legal information relevant for the Paety.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentShipToGlobalId

#### Summary

_Get global identifiers for the Ship-to Trade Party_

#### Signature

```php
public function getDocumentShipToGlobalId(?array $globalID): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the sellers global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentShipToTaxRegistration

#### Summary

_Get Tax registration to Ship-To Trade party_

#### Signature

```php
public function getDocumentShipToTaxRegistration(?array $taxreg): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of sales tax identification numbers of the seller indexed by Scheme identifier (e.g.: __FC__ for _Tax number of the seller_ and __VA__<br/>for _Sales tax identification number of the seller_)

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentShipToAddress

#### Summary

_Get the postal address of the Ship-To party_

#### Signature

```php
public function getDocumentShipToAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?string $subdivision,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the party's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>The identifier for an addressable group of properties according to the relevant postal service.
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | <br/>The subdivision of a country.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentShipToLegalOrganisation

#### Summary

_Set legal organisation of the Ship-To party_

#### Signature

```php
public function getDocumentShipToLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | The identifier for the identification scheme of the legal<br/>registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,<br/>0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | A name by which the party is known, if different from the party's name<br/>(also known as the company name)

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentShipToContact

#### Summary

_Seek to the first ship-to contact._

_Returns true if a first ship-to contact is available, otherwise false<br/>You should use this together with OrderDocumentReader::getDocumentShipToContact_

#### Signature

```php
public function firstDocumentShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipToContact

#### Summary

_Seek to the next available ship-to contact._

_Returns true if another ship-to contact is available, otherwise false<br/>You should use this together with OrderDocumentReader::getDocumentShipToContact_

#### Signature

```php
public function nextDocumentShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipToContact

#### Summary

_Get contact of the Ship-To party_

#### Signature

```php
public function getDocumentShipToContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
  ?string $contacttypecode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>A phone number for the contact point.
| contactfaxno | string | :heavy_check_mark: | <br/>A fax number for the contact point.
| contactemailadd | string | :heavy_check_mark: | <br/>An e-mail address for the contact point.
| contacttypecode | string | :heavy_check_mark: | <br/>The code specifying the type of trade contact. To be chosen from the entries in UNTDID 3139

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentShipToElectronicAddress

#### Summary

_Set the universal communication info for the Ship-To Trade Party_

#### Signature

```php
public function getDocumentShipToElectronicAddress(?string $uriType, ?string $uriId): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriType | string | :heavy_check_mark: | <br/>Identifies the electronic address to which the application level response to the order may be delivered.
| uriId | string | :heavy_check_mark: | <br/>The identification scheme identifier of the electronic address. The scheme identifier shall be chosen<br/>from a list to be maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentShipFrom

#### Summary

_Get information about the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function getDocumentShipFrom(?string $name, ?array $id, ?string $description): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The full formal name by which the party is registered in the national registry of<br/>legal entities or as a Taxable person or otherwise trades as a person or persons.
| id | array | :heavy_check_mark: | <br/>An identification of the Party. The identification scheme identifier of the Party identifier.
| description | string | :heavy_check_mark: | <br/>Additional legal information relevant for the Paety.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentShipFromGlobalId

#### Summary

_Get global identifier of the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function getDocumentShipFromGlobalId(?array $globalID): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the sellers global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentShipFromTaxRegistration

#### Summary

_Get Tax registration of the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function getDocumentShipFromTaxRegistration(?array $taxreg): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of sales tax identification numbers of the seller indexed by Scheme identifier (e.g.: __FC__ for _Tax number of the seller_ and __VA__<br/>for _Sales tax identification number of the seller_)

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentShipFromAddress

#### Summary

_Get the postal address of the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function getDocumentShipFromAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?string $subdivision,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the party's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>The identifier for an addressable group of properties according to the relevant postal service.
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | <br/>The subdivision of a country.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentShipFromLegalOrganisation

#### Summary

_Set legal organisation of the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function getDocumentShipFromLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | The identifier for the identification scheme of the legal<br/>registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,<br/>0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | A name by which the party is known, if different from the party's name<br/>(also known as the company name)

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentShipFromContact

#### Summary

_Seek to the first ship-from contact of the document._

_Returns true if a ship-to contact is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentShipFromContact_

#### Signature

```php
public function firstDocumentShipFromContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipFromContact

#### Summary

_Seek to the next available first ship-to contact of the document._

_Returns true if another ship-to contact is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentShipFromContact_

#### Signature

```php
public function nextDocumentShipFromContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipFromContact

#### Summary

_Get contact of the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function getDocumentShipFromContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
  ?string $contacttypecode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>A phone number for the contact point.
| contactfaxno | string | :heavy_check_mark: | <br/>A fax number for the contact point.
| contactemailadd | string | :heavy_check_mark: | <br/>An e-mail address for the contact point.
| contacttypecode | string | :heavy_check_mark: | <br/>The code specifying the type of trade contact. To be chosen from the entries in UNTDID 3139

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentShipFromElectronicAddress

#### Summary

_Get the universal communication info for the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function getDocumentShipFromElectronicAddress(?string $uriType, ?string $uriId): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriType | string | :heavy_check_mark: | <br/>Identifies the electronic address to which the application level response to the order may be delivered.
| uriId | string | :heavy_check_mark: | <br/>The identification scheme identifier of the electronic address. The scheme identifier shall be chosen<br/>from a list to be maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentRequestedDeliverySupplyChainEvent

#### Summary

_Seek to the first document requested delivery supply chain event of the document._

_Returns true if a first event is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentRequestedDeliverySupplyChainEvent_

#### Signature

```php
public function firstDocumentRequestedDeliverySupplyChainEvent(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentRequestedDeliverySupplyChainEvent

#### Summary

_Seek to the next document requested delivery supply chain event of the document._

_Returns true if a event is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentRequestedDeliverySupplyChainEvent_

#### Signature

```php
public function nextDocumentRequestedDeliverySupplyChainEvent(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentRequestedDeliverySupplyChainEvent

#### Summary

_Get the requested date or period on which delivery is requested<br/>This method should be used together with __OrderDocumentReader::firstDocumentRequestedDeliverySupplyChainEvent__<br/>and __OrderDocumentReader::nextDocumentRequestedDeliverySupplyChainEvent___

#### Signature

```php
public function getDocumentRequestedDeliverySupplyChainEvent(
  ?DateTime $occurrenceDateTime,
  ?DateTime $startDateTime,
  ?DateTime $endDateTime,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| occurrenceDateTime | DateTime | :heavy_check_mark: | <br/>A Requested Date on which Delivery is requested
| startDateTime | DateTime | :heavy_check_mark: | <br/>The Start Date of he Requested Period on which Delivery is requested
| endDateTime | DateTime | :heavy_check_mark: | <br/>The End Date of he Requested Period on which Delivery is requested

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentRequestedDespatchSupplyChainEvent

#### Summary

_Seek to the first document requested despatch supply chain event of the document._

_Returns true if a first event is available, otherwise false<br/>You may use this together with OrderDocumentReader::getRequestedDespatchSupplyChainEvent<br/>(This is the date or period on which delivery is requested)_

#### Signature

```php
public function firstDocumentRequestedDespatchSupplyChainEvent(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentRequestedDespatchSupplyChainEvent

#### Summary

_Seek to the next document requested despatch supply chain event of the document._

_Returns true if a event is available, otherwise false<br/>You may use this together with OrderDocumentReader::getRequestedDespatchSupplyChainEvent<br/>(This is the date or period on which delivery is requested)_

#### Signature

```php
public function nextDocumentRequestedDespatchSupplyChainEvent(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentRequestedDespatchSupplyChainEvent

#### Summary

_Get the requested date or period on which delivery is requested<br/>This method should be used together with __OrderDocumentReader::firstDocumentRequestedDespatchSupplyChainEvent__<br/>and __OrderDocumentReader::nextDocumentRequestedDespatchSupplyChainEvent___

#### Signature

```php
public function getDocumentRequestedDespatchSupplyChainEvent(
  ?DateTime $occurrenceDateTime,
  ?DateTime $startDateTime,
  ?DateTime $endDateTime,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| occurrenceDateTime | DateTime | :heavy_check_mark: | <br/>A Requested Date on which Pick up is requested
| startDateTime | DateTime | :heavy_check_mark: | <br/>The Start Date of he Requested Period on which Pick up is requested
| endDateTime | DateTime | :heavy_check_mark: | <br/>The End Date of he Requested Period on which Pick up is requested

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentInvoicee

#### Summary

_Get detailed information on the Party to which the invoice must be sent_

#### Signature

```php
public function getDocumentInvoicee(?string $name, ?array $id, ?string $description): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The full formal name by which the party is registered in the national registry of<br/>legal entities or as a Taxable person or otherwise trades as a person or persons.
| id | array | :heavy_check_mark: | <br/>An identification of the Party. The identification scheme identifier of the Party identifier.
| description | string | :heavy_check_mark: | <br/>Additional legal information relevant for the Paety.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentInvoiceeGlobalId

#### Summary

_Get global identifier of the Party to which the invoice must be sent._

#### Signature

```php
public function getDocumentInvoiceeGlobalId(?array $globalID): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the sellers global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentInvoiceeTaxRegistration

#### Summary

_Get Tax registration to the Party to which the invoice must be sent_

#### Signature

```php
public function getDocumentInvoiceeTaxRegistration(?array $taxreg): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of sales tax identification numbers of the seller indexed by Scheme identifier (e.g.: __FC__ for _Tax number of the seller_ and __VA__<br/>for _Sales tax identification number of the seller_)

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentInvoiceeAddress

#### Summary

_Get the address of the Party to which the invoice must be sent_

#### Signature

```php
public function getDocumentInvoiceeAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?string $subdivision,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the invoicee's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the invoicee's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the invoicee' address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>The identifier for an addressable group of properties according to the relevant postal service.
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the invoicee' address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | <br/>The subdivision of a country.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentInvoiceeLegalOrganisation

#### Summary

_Get the legal organisation of the Party to which the invoice must be sent_

#### Signature

```php
public function getDocumentInvoiceeLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>invoice as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer and invoice
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal<br/>registration of the invoice. If the identification scheme is used, it must be selected from<br/>ISO/IEC 6523 list
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the invoice is known, if different from the invoice's name<br/>(also known as the company name)

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentInvoiceeContact

#### Summary

_Seek to the first contact of the Party to which the invoice must be sent._

_Returns true if a first invoice contact is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentinvoiceeContact_

#### Signature

```php
public function firstDocumentInvoiceeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoiceeContact

#### Summary

_Seek to the next available contact of the Party to which the invoice must be sent._

_Returns true if another invoicee contact is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentInvoiceeContact_

#### Signature

```php
public function nextDocumentInvoiceeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoiceeContact

#### Summary

_Get detailed information on the Party to which the invoice must be sent_

#### Signature

```php
public function getDocumentInvoiceeContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
  ?string $contacttypecode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>A phone number for the contact point.
| contactfaxno | string | :heavy_check_mark: | <br/>A fax number for the contact point.
| contactemailadd | string | :heavy_check_mark: | <br/>An e-mail address for the contact point.
| contacttypecode | string | :heavy_check_mark: | <br/>The code specifying the type of trade contact. To be chosen from the entries in UNTDID 3139

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentInvoiceeElectronicAddress

#### Summary

_Set the universal communication info for the Party to which the invoice must be sent_

#### Signature

```php
public function getDocumentInvoiceeElectronicAddress(?string $uriType, ?string $uriId): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriType | string | :heavy_check_mark: | <br/>Identifies the electronic address to which the application level response to the order may be delivered.
| uriId | string | :heavy_check_mark: | <br/>The identification scheme identifier of the electronic address. The scheme identifier shall be chosen<br/>from a list to be maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPaymentMeans

#### Summary

_Seek to the first payment means of the document._

_Returns true if a first payment mean is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentPaymentMeans_

#### Signature

```php
public function firstDocumentPaymentMeans(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPaymentMeans

#### Summary

_Seek to the next payment means of the document<br/>Returns true if another payment mean is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentPaymentMeans_

#### Signature

```php
public function nextDocumentPaymentMeans(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPaymentMeans

#### Summary

_Get detailed information on the payment method_

#### Signature

```php
public function getDocumentPaymentMeans(
  ?string $paymentMeansCode,
  ?string $paymentMeansInformation,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| paymentMeansCode | string | :heavy_check_mark: | <br/>The means, expressed as code, for how a payment is expected to be or has been settled.<br/>Entries from the UNTDID 4461 code list  shall be used. Distinction should be made between<br/>SEPA and non-SEPA payments, and between credit payments, direct debits, card payments and<br/>other instruments.
| paymentMeansInformation | string | :heavy_check_mark: | <br/>Such as cash, credit transfer, direct debit, credit card, etc.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPaymentTerms

#### Summary

_Seek to the first documents payment terms position<br/>Returns true if the first position is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentPaymentTerm_

#### Signature

```php
public function firstDocumentPaymentTerms(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPaymentTerms

#### Summary

_Seek to the next documents payment terms position<br/>Returns true if a other position is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentPaymentTerm_

#### Signature

```php
public function nextDocumentPaymentTerms(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPaymentTerm

#### Summary

_Get currently seeked payment term<br/>This controlled by firstDocumentPaymentTerms and nextDocumentPaymentTerms methods_

#### Signature

```php
public function getDocumentPaymentTerm(?string $paymentTermsDescription): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| paymentTermsDescription | string | :heavy_check_mark: | <br/>A text description of the payment terms that apply to the payment amount due (including a<br/>description of possible penalties). Note: This element can contain multiple lines and<br/>multiple conditions.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentTax

#### Summary

_Seek to the first document tax<br/>Returns true if a first tax (at document level) is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentTax_

#### Signature

```php
public function firstDocumentTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentTax

#### Summary

_Seek to the next document tax<br/>Returns true if another tax (at document level) is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentTax_

#### Signature

```php
public function nextDocumentTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentTax

#### Summary

_Get current VAT breakdown (at document level)_

#### Signature

```php
public function getDocumentTax(
  ?string $categoryCode,
  ?string $typeCode,
  ?float $basisAmount,
  ?float $calculatedAmount,
  ?float $rateApplicablePercent,
  ?string $exemptionReason,
  ?string $exemptionReasonCode,
  ?float $lineTotalBasisAmount,
  ?float $allowanceChargeBasisAmount,
  ?string $dueDateTypeCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :heavy_check_mark: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| typeCode | string | :heavy_check_mark: | <br/>Coded description of a sales tax category. Note: Fixed value = "VAT"
| basisAmount | float | :heavy_check_mark: | <br/>Tax base amount, Each sales tax breakdown must show a category-specific tax base amount.
| calculatedAmount | float | :heavy_check_mark: | <br/>The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying<br/>the amount to be taxed according to the sales tax category by the sales tax rate applicable<br/>for the sales tax category concerned
| rateApplicablePercent | float | :heavy_check_mark: | <br/>The sales tax rate, expressed as the percentage applicable to the sales tax category in<br/>question. Note: The code of the sales tax category and the category-specific sales tax rate<br/>must correspond to one another. The value to be given is the percentage. For example, the<br/>value 20 is given for 20% (and not 0.2)
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.
| lineTotalBasisAmount | float | :heavy_check_mark: | <br/>Tax rate goods amount
| allowanceChargeBasisAmount | float | :heavy_check_mark: | <br/>Total amount of surcharges and deductions of the tax rate at document level
| dueDateTypeCode | string | :heavy_check_mark: | <br/>The code for the date on which sales tax becomes relevant for the seller and the buyer.<br/>The code must distinguish between the following entries from UNTDID 2005:<br/> - date of issue of the invoice document<br/> - actual delivery date<br/> - Date of payment.<br/><br/>The VAT Collection Date Code is used when the VAT Collection Date is not known for VAT purposes<br/>when the invoice is issued.<br/><br/>The semantic values cited in the standard, which are represented by the values 3, 35, 432 in<br/>UNTDID2005, are mapped to the following values of UNTDID2475, which is the relevant code list<br/>supported by CII 16B:<br/> - 5: date of issue of the invoice<br/> - 29: Delivery date, current status<br/> - 72: Paid to date<br/><br/>In Germany, the date of delivery and service is decisive.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentAllowanceCharge

#### Summary

_Seek to the first documents allowance charge. Returns true if the first allowance/charge is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentAllowanceCharge_

#### Signature

```php
public function firstDocumentAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentAllowanceCharge

#### Summary

_Seek to the next documents allowance charge. Returns true if another allowance/charge is available, otherwise false<br/>You may use this together with OrderDocumentReader::getDocumentAllowanceCharge_

#### Signature

```php
public function nextDocumentAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentAllowanceCharge

#### Summary

_Get information about the currently seeked surcharges and charges applicable to the<br/>bill as a whole, Deductions, such as for withheld taxes may also be specified in this group_

#### Signature

```php
public function getDocumentAllowanceCharge(
  ?float $actualAmount,
  ?bool $isCharge,
  ?string $taxCategoryCode,
  ?string $taxTypeCode,
  ?float $rateApplicablePercent,
  ?float $sequence,
  ?float $calculationPercent,
  ?float $basisAmount,
  ?float $basisQuantity,
  ?string $basisQuantityUnitCode,
  ?string $reasonCode,
  ?string $reason,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :heavy_check_mark: | <br/>Amount of the surcharge or discount at document level
| isCharge | bool | :heavy_check_mark: | <br/>Switch that indicates whether the following data refer to an allowance or a discount, true means that<br/>this an charge
| taxCategoryCode | string | :heavy_check_mark: | <br/>A coded indication of which sales tax category applies to the surcharge or deduction at document level<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta/Melilla)
| taxTypeCode | string | :heavy_check_mark: | <br/>Code for the VAT category of the surcharge or charge at document level. Note: Fixed value = "VAT"
| rateApplicablePercent | float | :heavy_check_mark: | <br/>VAT rate for the surcharge or discount on document level. Note: The code of the sales tax category<br/>and the category-specific sales tax rate must correspond to one another. The value to be given is<br/>the percentage. For example, the value 20 is given for 20% (and not 0.2)
| sequence | float | :heavy_check_mark: | <br/>Calculation order
| calculationPercent | float | :heavy_check_mark: | <br/>Percentage surcharge or discount at document level
| basisAmount | float | :heavy_check_mark: | <br/>The base amount that may be used in conjunction with the percentage of the surcharge or discount<br/>at document level to calculate the amount of the discount at document level
| basisQuantity | float | :heavy_check_mark: | <br/>Basismenge des Rabatts
| basisQuantityUnitCode | string | :heavy_check_mark: | <br/>Einheit der Preisbasismenge<br/> - Codeliste: Rec. N°20 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dass<br/>   beide Listen kombiniert anzuwenden sind.<br/> - Codeliste: Rec. N°21 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dass<br/>   beide Listen kombiniert anzuwenden sind.
| reasonCode | string | :heavy_check_mark: | <br/>The reason given as a code for the surcharge or discount at document level. Note: Use entries from<br/>the UNTDID 5189 code list. The code of the reason for the surcharge or discount at document level<br/>and the reason for the surcharge or discount at document level must correspond to each other<br/><br/>Code list: UNTDID 7161 Complete list, code list: UNTDID 5189 Restricted<br/>Include PEPPOL subset:<br/> - 41 - Bonus for works ahead of schedule<br/> - 42 - Other bonus<br/> - 60 - Manufacturer’s consumer discount<br/> - 62 - Due to military status<br/> - 63 - Due to work accident<br/> - 64 - Special agreement<br/> - 65 - Production error discount<br/> - 66 - New outlet discount<br/> - 67 - Sample discount<br/> - 68 - End-of-range discount<br/> - 70 - Incoterm discount<br/> - 71 - Point of sales threshold allowance<br/> - 88 - Material surcharge/deduction<br/> - 95 - Discount<br/> - 100 - Special rebate<br/> - 102 - Fixed long term<br/> - 103 - Temporary<br/> - 104 - Standard<br/> - 105 - Yearly turnover
| reason | string | :heavy_check_mark: | <br/>The reason given in text form for the surcharge or discount at document level

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentReceivableSpecifiedTradeAccountingAccount

#### Summary

_Get an AccountingAccount_

#### Signature

```php
public function getDocumentReceivableSpecifiedTradeAccountingAccount(
  ?string $id,
  ?string $typeCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :heavy_check_mark: | <br/>A textual value that specifies where to book the relevant data into the Buyer's financial accounts.
| typeCode | string | :heavy_check_mark: | <br/>The code specifying the type of trade accounting account, such as general (main), secondary, cost accounting or budget account.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPosition

#### Summary

_Seek to the first document position<br/>Returns true if the first position is available, otherwise false<br/>You may use it together with getDocumentPositionGenerals_

#### Signature

```php
public function firstDocumentPosition(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPosition

#### Summary

_Seek to the next document position<br/>Returns true if another position is available, otherwise false<br/>You may use it together with getDocumentPositionGenerals_

#### Signature

```php
public function nextDocumentPosition(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionGenerals

#### Summary

_Get general information of the current position_

#### Signature

```php
public function getDocumentPositionGenerals(?string $lineid, ?string $lineStatusCode): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineid | string | :heavy_check_mark: | <br/>A unique identifier for the relevant item within the invoice (item number)
| lineStatusCode | string | :heavy_check_mark: | <br/>Indicates whether the invoice item contains prices that must be taken into account when<br/>calculating the invoice amount, or whether it only contains information.<br/>The following code should be used: TYPE_LINE

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPositionNote

#### Summary

_Seek to the first document position note<br/>Returns true if the first note (at line level) is available, otherwise false<br/>You may use it together with getDocumentPositionNote_

#### Signature

```php
public function firstDocumentPositionNote(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionNote

#### Summary

_Seek to the next document position note<br/>Returns true if there is one more note (at line level) available, otherwise false<br/>You may use it together with getDocumentPositionNote_

#### Signature

```php
public function nextDocumentPositionNote(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionNote

#### Summary

_Get detailed information on the free text on the position_

#### Signature

```php
public function getDocumentPositionNote(
  ?string $content,
  ?string $contentCode,
  ?string $subjectCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :heavy_check_mark: | <br/>A free text that contains unstructured information that is relevant to the invoice item
| contentCode | string | :heavy_check_mark: | <br/>Text modules agreed bilaterally, which are transmitted here as code.
| subjectCode | string | :heavy_check_mark: | <br/>Free text for the position (code for the type)<br/>__Codelist:__ UNTDID 4451

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionProductDetails

#### Summary

_Get product details to the last retrieved position (line) in the document_

#### Signature

```php
public function getDocumentPositionProductDetails(
  ?string $name,
  ?string $description,
  ?string $sellerAssignedID,
  ?string $buyerAssignedID,
  ?array $globalID,
  ?string $batchId,
  ?string $brandName,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>A name of the item (item name)
| description | string | :heavy_check_mark: | <br/>A textual description of a use of this item.
| sellerAssignedID | string | :heavy_check_mark: | <br/>An identifier assigned to the item by the seller
| buyerAssignedID | string | :heavy_check_mark: | <br/>An identifier, assigned by the Buyer, for the item.
| globalID | array | :heavy_check_mark: | <br/>Array of the sellers global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency.
| batchId | string | :heavy_check_mark: | <br/>A batch identifier for this item.
| brandName | string | :heavy_check_mark: | <br/>The brand name, expressed as text, for this item.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPositionProductCharacteristic

#### Summary

_Seek to the first document position product characteristic<br/>Returns true if the first product characteristic is available, otherwise false<br/>You may use it together with getDocumentPositionProductCharacteristic_

#### Signature

```php
public function firstDocumentPositionProductCharacteristic(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionProductCharacteristic

#### Summary

_Seek to the next document position product characteristic<br/>Returns true if the next position product characteristic is available, otherwise false<br/>You may use it together with getDocumentPositionProductCharacteristic_

#### Signature

```php
public function nextDocumentPositionProductCharacteristic(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionProductCharacteristic

#### Summary

_Set (single) extra characteristics to the formerly added product._

_Contains information about the characteristics of the goods and services invoiced_

#### Signature

```php
public function getDocumentPositionProductCharacteristic(
  ?string $description,
  ?array $values,
  ?string $typecode,
  ?float $measureValue,
  ?string $measureUnitCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :heavy_check_mark: | <br/>The name of the attribute or property of the product such as "Colour"
| values | array | :heavy_check_mark: | <br/>The values of the attribute or property of the product such as "Red"
| typecode | string | :heavy_check_mark: | <br/>Type of product property (code). The codes must be taken from the<br/>UNTDID 6313 codelist. Available only in the Extended-Profile
| measureValue | float | :heavy_check_mark: | <br/>A measure of a value for this product characteristic.
| measureUnitCode | string | :heavy_check_mark: | <br/>A unit for the measure value for this product characteristic. To be chosen from the entries in UNTDID xxx

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPositionProductClassification

#### Summary

_Seek to the first document position product classification<br/>Returns true if the first product classification is available, otherwise false<br/>You may use it together with getDocumentPositionProductClassification_

#### Signature

```php
public function firstDocumentPositionProductClassification(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionProductClassification

#### Summary

_Seek to the next document position product classification<br/>Returns true if the next product classification is available, otherwise false<br/>You may use it together with getDocumentPositionProductClassification_

#### Signature

```php
public function nextDocumentPositionProductClassification(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionProductClassification

#### Summary

_Get detailed information on product classification_

#### Signature

```php
public function getDocumentPositionProductClassification(
  ?string $classCode,
  ?string $className,
  ?string $listID,
  ?string $listVersionID,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| classCode | string | :heavy_check_mark: | <br/>A code for classifying the item by its type or nature.<br/>Classification codes are used to allow grouping of similar items for a various purposes e.g.<br/>public procurement (CPV), e-Commerce (UNSPSC) etc. The identification scheme shall be chosen<br/>from the entries in UNTDID 7143
| className | string | :heavy_check_mark: | <br/>A class name, expressed as text, for this product classification
| listID | string | :heavy_check_mark: | <br/>The identification scheme identifier of Item classification identifier<br/>Identification scheme must be chosen among the values available in UNTDID 7143
| listVersionID | string | :heavy_check_mark: | <br/>Scheme version identifier

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPositionProductInstance

#### Summary

_Seek to the first document position product instance<br/>Returns true if the first product instance is available, otherwise false<br/>You may use it together with getDocumentPositionProductInstance_

#### Signature

```php
public function firstDocumentPositionProductInstance(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionProductInstance

#### Summary

_Seek to the next document position product Instance<br/>Returns true if the next product Instance is available, otherwise false<br/>You may use it together with getDocumentPositionProductInstance_

#### Signature

```php
public function nextDocumentPositionProductInstance(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionProductInstance

#### Summary

_Get the unique batch identifier for this trade product instance and<br/>the unique supplier assigned serial identifier for this trade product instance._

#### Signature

```php
public function getDocumentPositionProductInstance(?string $batchID, ?string $serialId): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| batchID | string | :heavy_check_mark: | <br/>The unique batch identifier for this trade product instance
| serialId | string | :heavy_check_mark: | <br/>The unique supplier assigned serial identifier for this trade product instance.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionSupplyChainPackaging

#### Summary

_Get the supply chain packaging information_

#### Signature

```php
public function getDocumentPositionSupplyChainPackaging(
  ?string $typeCode,
  ?float $width,
  ?string $widthUnitCode,
  ?float $length,
  ?string $lengthUnitCode,
  ?float $height,
  ?string $heightUnitCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| typeCode | string | :heavy_check_mark: | <br/>The code specifying the type of supply chain packaging.<br/>To be chosen from the entries in UNTDID 7065
| width | float | :heavy_check_mark: | <br/>The measure of the width component of this spatial dimension.
| widthUnitCode | string | :heavy_check_mark: | <br/>Unit Code of the measure of the width component of this spatial dimension.
| length | float | :heavy_check_mark: | <br/>The measure of the length component of this spatial dimension.
| lengthUnitCode | string | :heavy_check_mark: | <br/>Unit Code of the measure of the Length component of this spatial dimension.
| height | float | :heavy_check_mark: | <br/>The measure of the height component of this spatial dimension.
| heightUnitCode | string | :heavy_check_mark: | <br/>Unit Code of the measure of the Height component of this spatial dimension.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionProductOriginTradeCountry

#### Summary

_Get information on the product origin_

#### Signature

```php
public function getDocumentPositionProductOriginTradeCountry(?string $country): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| country | string | :heavy_check_mark: | <br/>The code identifying the country from which the item originates.<br/>The lists of valid countries are registered with the EN ISO 3166-1 Maintenance agency, “Codes for the<br/>representation of names of countries and their subdivisions”.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPositionProductReferencedDocument

#### Summary

_Seek to the first document position product referenced document<br/>Returns true if the first product referenced document is available, otherwise false<br/>You may use it together with getDocumentPositionProductReferencedDocument_

#### Signature

```php
public function firstDocumentPositionProductReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionProductReferencedDocument

#### Summary

_Seek to the next document position product referenced document<br/>Returns true if the next product referenced document is available, otherwise false<br/>You may use it together with getDocumentPositionProductReferencedDocument_

#### Signature

```php
public function nextDocumentPositionProductReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionProductReferencedDocument

#### Summary

_Get an additional product reference document at position level_

#### Signature

```php
public function getDocumentPositionProductReferencedDocument(
  ?string $issuerassignedid,
  ?string $typecode,
  ?string $uriid,
  ?string $lineid,
  ?string $name,
  ?string $reftypecode,
  ?DateTime $issueddate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>The unique issuer assigned identifier for this referenced document.
| typecode | string | :heavy_check_mark: | <br/>The code specifying the type of referenced document.<br/>To be chosen from the entries in UNTDID 1001
| uriid | string | :heavy_check_mark: | <br/>The unique Uniform Resource Identifier (URI) for this referenced document.
| lineid | string | :heavy_check_mark: |
| name | string | :heavy_check_mark: | <br/>A name, expressed as text, for this referenced document.
| reftypecode | string | :heavy_check_mark: |
| issueddate | DateTime | :heavy_check_mark: |

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionProductReferencedDocumentBinaryData

#### Summary

_Get the binary data of an additional product reference document at position level_

#### Signature

```php
public function getDocumentPositionProductReferencedDocumentBinaryData(
  ?string $binarydatafilename,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| binarydatafilename | string | :heavy_check_mark: | <br/>The fuill-qualified filename where the data where stored. If no binary data are<br/>available, this value will be empty

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPositionAdditionalReferencedDocument

#### Summary

_Seek to the first documents position additional referenced document<br/>Returns true if the first position is available, otherwise false<br/>You may use it together with getDocumentPositionAdditionalReferencedDocument_

#### Signature

```php
public function firstDocumentPositionAdditionalReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionAdditionalReferencedDocument

#### Summary

_Seek to the next documents position additional referenced document<br/>Returns true if the first position is available, otherwise false<br/>You may use it together with getDocumentPositionAdditionalReferencedDocument_

#### Signature

```php
public function nextDocumentPositionAdditionalReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionAdditionalReferencedDocument

#### Summary

_Get an additional Document reference on a position_

#### Signature

```php
public function getDocumentPositionAdditionalReferencedDocument(
  ?string $issuerassignedid,
  ?string $typecode,
  ?string $uriid,
  ?string $lineid,
  ?string $name,
  ?string $reftypecode,
  ?DateTime $issueddate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for<br/>an object on which the invoice is based, or an identifier of the document on which the invoice is based.
| typecode | string | :heavy_check_mark: | <br/>Type of referenced document (See codelist UNTDID 1001)<br/> - Code 916 "reference paper" is used to reference the identification of the document on which the invoice is based<br/> - Code 50 "Price / sales catalog response" is used to reference the tender or the lot<br/> - Code 130 "invoice data sheet" is used to reference an identifier for an object specified by the seller.
| uriid | string | :heavy_check_mark: | <br/>The Uniform Resource Locator (URL) at which the external document is available. A means of finding the resource<br/>including the primary access method intended for it, e.g. http: // or ftp: //. The location of the external document<br/>must be used if the buyer needs additional information to support the amounts billed. External documents are not part<br/>of the invoice. Access to external documents can involve certain risks.
| lineid | string | :heavy_check_mark: | <br/>The referenced position identifier in the additional document
| name | string | :heavy_check_mark: | <br/>A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| reftypecode | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the<br/>recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected<br/>from UNTDID 1153 in accordance with the code list entries.
| issueddate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Additional Document.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionAdditionalReferencedDocumentBinaryData

#### Summary

_Get the binary data of an additional Document reference on a position_

#### Signature

```php
public function getDocumentPositionAdditionalReferencedDocumentBinaryData(
  ?string $binarydatafilename,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| binarydatafilename | string | :heavy_check_mark: | <br/>The fuill-qualified filename where the data where stored. If no binary data are<br/>available, this value will be empty

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionBuyerOrderReferencedDocument

#### Summary

_Get details of the related buyer order position_

#### Signature

```php
public function getDocumentPositionBuyerOrderReferencedDocument(?string $buyerOrderRefLineId): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerOrderRefLineId | string | :heavy_check_mark: | <br/>An identifier for a position within an order placed by the buyer. Note: Reference is made to the order<br/>reference at the document level.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionQuotationReferencedDocument

#### Summary

_Get details of the related quotation position_

#### Signature

```php
public function getDocumentPositionQuotationReferencedDocument(
  ?string $quotationRefId,
  ?string $quotationRefLineId,
  ?DateTime $quotationRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| quotationRefId | string | :heavy_check_mark: | <br/>The quotation document referenced in this line trade agreement
| quotationRefLineId | string | :heavy_check_mark: | <br/>The unique identifier of a line in this Quotation referenced document
| quotationRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Quotation.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionGrossPrice

#### Summary

_Get the unit price excluding sales tax before deduction of the discount on the item price._

#### Signature

```php
public function getDocumentPositionGrossPrice(
  ?float $chargeAmount,
  ?float $basisQuantity,
  ?string $basisQuantityUnitCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| chargeAmount | float | :heavy_check_mark: | <br/>The unit price excluding sales tax before deduction of the discount on the item price.<br/>Note: If the price is shown according to the net calculation, the price must also be shown<br/>according to the gross calculation.
| basisQuantity | float | :heavy_check_mark: | <br/>The number of item units for which the price applies (price base quantity)
| basisQuantityUnitCode | string | :heavy_check_mark: | <br/>The unit code of the number of item units for which the price applies (price base quantity)

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Seek to the first documents position gross price allowance/charge position<br/>Returns true if the first gross price allowance/charge position is available, otherwise false<br/>You may use it together with getDocumentPositionGrossPriceAllowanceCharge_

#### Signature

```php
public function firstDocumentPositionGrossPriceAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Seek to the next documents position gross price allowance/charge position<br/>Returns true if a other gross price allowance/charge position is available, otherwise false<br/>You may use it together with getDocumentPositionGrossPriceAllowanceCharge_

#### Signature

```php
public function nextDocumentPositionGrossPriceAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Get detailed information on surcharges and discounts_

#### Signature

```php
public function getDocumentPositionGrossPriceAllowanceCharge(
  ?float $actualAmount,
  ?bool $isCharge,
  ?float $calculationPercent,
  ?float $basisAmount,
  ?string $reason,
  ?string $taxTypeCode,
  ?string $taxCategoryCode,
  ?float $rateApplicablePercent,
  ?float $sequence,
  ?float $basisQuantity,
  ?string $basisQuantityUnitCode,
  ?string $reasonCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :heavy_check_mark: | <br/>Discount on the item price. The total discount subtracted from the gross price to calculate the<br/>net price. Note: Only applies if the discount is given per unit and is not included in the gross price.
| isCharge | bool | :heavy_check_mark: | <br/>Switch for surcharge/discount, if true then its an charge
| calculationPercent | float | :heavy_check_mark: | <br/>Discount/surcharge in percent. Up to level EN16931, only the final result of the discount (ActualAmount)<br/>is transferred
| basisAmount | float | :heavy_check_mark: | <br/>Base amount of the discount/surcharge
| reason | string | :heavy_check_mark: | <br/>Reason for surcharge/discount (free text)
| taxTypeCode | string | :heavy_check_mark: |
| taxCategoryCode | string | :heavy_check_mark: |
| rateApplicablePercent | float | :heavy_check_mark: |
| sequence | float | :heavy_check_mark: |
| basisQuantity | float | :heavy_check_mark: |
| basisQuantityUnitCode | string | :heavy_check_mark: |
| reasonCode | string | :heavy_check_mark: |

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionNetPrice

#### Summary

_Get detailed information on the net price of the item_

#### Signature

```php
public function getDocumentPositionNetPrice(
  ?float $chargeAmount,
  ?float $basisQuantity,
  ?string $basisQuantityUnitCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| chargeAmount | float | :heavy_check_mark: | <br/>The price of an item, exclusive of VAT, after subtracting item price discount.<br/>The Item net price has to be equal with the Item gross price less the Item price discount.
| basisQuantity | float | :heavy_check_mark: | <br/>The number of item units to which the price applies.
| basisQuantityUnitCode | string | :heavy_check_mark: | <br/>The unit of measure that applies to the Item price base quantity.<br/>The Item price base quantity unit of measure shall be the same as the requested quantity unit of measure.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionNetPriceTax

#### Summary

_Tax included for B2C on position level_

#### Signature

```php
public function getDocumentPositionNetPriceTax(
  ?string $categoryCode,
  ?string $typeCode,
  ?float $rateApplicablePercent,
  ?float $calculatedAmount,
  ?string $exemptionReason,
  ?string $exemptionReasonCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :heavy_check_mark: | <br/>Coded description of a sales tax category<br/>The code specifying the category to which this trade related tax, levy or duty applies, such as codes<br/>for "Exempt from Tax", "Standard Rate", "Free Export Item - Tax Not Charged". Reference United Nations Code List (UNCL) 5305.<br/>The following entries of UNTDID 5305  are used (further clarification between brackets):<br/> - Standard rate (Liable for  TAX in a standard way)<br/> - Zero rated goods (Liable for TAX with a percentage rate of zero)<br/> - Exempt from tax<br/> - VAT Reverse Charge (Reverse charge VAT/IGIC/IPSI rules apply)<br/> - VAT exempt for intra community supply of goods (VAT/IGIC/IPSI not levied due to Intra-community supply rules)<br/> - Free export item, tax not charged<br/> - Services outside scope of tax (Sale is not subject to TAX)<br/> - Canary Islands General Indirect Tax (Liable for IGIC tax)<br/> - Liable for IPSI (Ceuta/Melilla tax)
| typeCode | string | :heavy_check_mark: | <br/>The code specifying the type of trade related tax, levy or duty, such as a code for a Value Added Tax (VAT).<br/>Reference United Nations Code List (UNCL) 5153<br/>Value = VAT for VAT, ENV for Environmental, EXC for excise duty
| rateApplicablePercent | float | :heavy_check_mark: | <br/>The VAT rate, represented as percentage that applies to the ordered item.
| calculatedAmount | float | :heavy_check_mark: | <br/>A monetary value resulting from the calculation of this trade related tax, levy or duty.
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionCatalogueReferencedDocument

#### Summary

_Get the Referenced Catalog ID applied to this line_

#### Signature

```php
public function getDocumentPositionCatalogueReferencedDocument(
  ?string $catalogueRefId,
  ?string $catalogueRefLineId,
  ?DateTime $catalogueRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| catalogueRefId | string | :heavy_check_mark: | <br/>Referenced Catalog ID applied to this line
| catalogueRefLineId | string | :heavy_check_mark: | <br/>Referenced Catalog LineID applied to this line
| catalogueRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Catalog.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionBlanketOrderReferencedDocument

#### Summary

_Get details of a blanket order referenced document on position-level_

#### Signature

```php
public function getDocumentPositionBlanketOrderReferencedDocument(
  ?string $blanketOrderRefLineId,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| blanketOrderRefLineId | string | :heavy_check_mark: | <br/>The unique identifier of a line in the Blanket Order referenced document

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPositionUltimateCustomerOrderReferencedDocument

#### Summary

_Seek to the first ultimate customer order referenced document (on line-level)<br/>If an applicable document exists, this function will return true, otherwise false<br/>You should use this together with OrderDocumentReader::getDocumentPositionUltimateCustomerOrderReferencedDocument_

#### Signature

```php
public function firstDocumentPositionUltimateCustomerOrderReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionUltimateCustomerOrderReferencedDocument

#### Summary

_Seek to the next ultimate customer order referenced document (on line-level)<br/>If another applicable document exists, this function will return true, otherwise false<br/>You should use this together with OrderDocumentReader::getDocumentPositionUltimateCustomerOrderReferencedDocument_

#### Signature

```php
public function nextDocumentPositionUltimateCustomerOrderReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionUltimateCustomerOrderReferencedDocument

#### Summary

_Get the ultimate customer order referenced document (on line level)<br/>Use this together with OrderDocumentReader::firstDocumentPositionUltimateCustomerOrderReferencedDocument<br/>and OrderDocumentReader::nextDocumentPositionUltimateCustomerOrderReferencedDocument_

#### Signature

```php
public function getDocumentPositionUltimateCustomerOrderReferencedDocument(
  ?string $ultimateCustomerOrderRefId,
  ?string $ultimateCustomerOrderRefLineId,
  ?DateTime $ultimateCustomerOrderRefDate,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| ultimateCustomerOrderRefId | string | :heavy_check_mark: | <br/>Ultimate Customer Order Referenced Doc ID applied to this line
| ultimateCustomerOrderRefLineId | string | :heavy_check_mark: | <br/>Ultimate Customer Order Referenced Doc LineID applied to this line
| ultimateCustomerOrderRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this Ultimate Customer Order Referenced Doc.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionPartialDelivery

#### Summary

_Get the indication, at line level, of whether or not this trade delivery can be partially delivered._

#### Signature

```php
public function getDocumentPositionPartialDelivery(?bool $partialDelivery): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| partialDelivery | bool | :heavy_check_mark: | <br/>If TRUE partial delivery is allowed

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionDeliverReqQuantity

#### Summary

_Get the quantity, at line level, requested for this trade delivery._

#### Signature

```php
public function getDocumentPositionDeliverReqQuantity(
  ?float $requestedQuantity,
  ?string $requestedQuantityUnitCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| requestedQuantity | float | :heavy_check_mark: | <br/>The quantity, at line level, requested for this trade delivery.
| requestedQuantityUnitCode | string | :heavy_check_mark: | <br/>Unit Code for the requested quantity.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionDeliverPackageQuantity

#### Summary

_Get the number of packages, at line level, in this trade delivery._

#### Signature

```php
public function getDocumentPositionDeliverPackageQuantity(
  ?float $packageQuantity,
  ?string $packageQuantityUnitCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| packageQuantity | float | :heavy_check_mark: | <br/>The number of packages, at line level, in this trade delivery.
| packageQuantityUnitCode | string | :heavy_check_mark: | <br/>Unit Code for the package quantity.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionDeliverPerPackageQuantity

#### Summary

_Get the number of packages, at line level, in this trade delivery._

#### Signature

```php
public function getDocumentPositionDeliverPerPackageQuantity(
  ?float $perPackageQuantity,
  ?string $perPackageQuantityUnitCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| perPackageQuantity | float | :heavy_check_mark: | <br/>The number of packages, at line level, in this trade delivery.
| perPackageQuantityUnitCode | string | :heavy_check_mark: | <br/>Unit Code for the package quantity.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionDeliverAgreedQuantity

#### Summary

_Get the quantity, at line level, agreed for this trade delivery._

#### Signature

```php
public function getDocumentPositionDeliverAgreedQuantity(
  ?float $agreedQuantity,
  ?string $agreedQuantityUnitCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| agreedQuantity | float | :heavy_check_mark: | <br/>The quantity, at line level, agreed for this trade delivery.
| agreedQuantityUnitCode | string | :heavy_check_mark: | <br/>Unit Code for the package quantity.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPositionRequestedDeliverySupplyChainEvent

#### Summary

_Seek to the first document position requested delivery supply chain event<br/>Returns true if the first requested delivery supply chain event is available, otherwise false<br/>You may use it together with getDocumentPositionRequestedDeliverySupplyChainEvent<br/>(The Requested Date or Period on which Delivery is requested)_

#### Signature

```php
public function firstDocumentPositionRequestedDeliverySupplyChainEvent(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionRequestedDeliverySupplyChainEvent

#### Summary

_Seek to the next document position requested delivery supply chain event<br/>Returns true if another requested delivery supply chain event is available, otherwise false<br/>You may use it together with getDocumentPositionRequestedDeliverySupplyChainEvent<br/>(The Requested Date or Period on which Delivery is requested)_

#### Signature

```php
public function nextDocumentPositionRequestedDeliverySupplyChainEvent(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionRequestedDeliverySupplyChainEvent

#### Summary

_Get the requested date or period on which delivery is requested (on position level)_

#### Signature

```php
public function getDocumentPositionRequestedDeliverySupplyChainEvent(
  ?DateTime $occurrenceDateTime,
  ?DateTime $startDateTime,
  ?DateTime $endDateTime,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| occurrenceDateTime | DateTime | :heavy_check_mark: | <br/>A Requested Date on which Delivery is requested
| startDateTime | DateTime | :heavy_check_mark: | <br/>The Start Date of he Requested Period on which Delivery is requested
| endDateTime | DateTime | :heavy_check_mark: | <br/>The End Date of he Requested Period on which Delivery is requested

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPositionRequestedDespatchSupplyChainEvent

#### Summary

_Seek to the first document position requested despatch supply chain event<br/>Returns true if the first requested despatch supply chain event is available, otherwise false<br/>You may use it together with getDocumentPositionRequestedDespatchSupplyChainEvent<br/>This is the Requested date or period on which pick up is requested (on position level)_

#### Signature

```php
public function firstDocumentPositionRequestedDespatchSupplyChainEvent(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionRequestedDespatchSupplyChainEvent

#### Summary

_Seek to the next document position requested despatch supply chain event<br/>Returns true if another requested despatch supply chain event is available, otherwise false<br/>You may use it together with getDocumentPositionRequestedDespatchSupplyChainEvent<br/>This is the Requested date or period on which pick up is requested (on position level)_

#### Signature

```php
public function nextDocumentPositionRequestedDespatchSupplyChainEvent(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionRequestedDespatchSupplyChainEvent

#### Summary

_Get the requested date or period on which delivery is requested (on position level)_

#### Signature

```php
public function getDocumentPositionRequestedDespatchSupplyChainEvent(
  ?DateTime $occurrenceDateTime,
  ?DateTime $startDateTime,
  ?DateTime $endDateTime,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| occurrenceDateTime | DateTime | :heavy_check_mark: | <br/>A Requested Date on which Pick up is requested
| startDateTime | DateTime | :heavy_check_mark: | <br/>The Start Date of he Requested Period on which Pick up is requested
| endDateTime | DateTime | :heavy_check_mark: | <br/>The End Date of he Requested Period on which Pick up is requested

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPositionTax

#### Summary

_Seek to the first document position tax<br/>Returns true if the first tax position is available, otherwise false<br/>You may use it together with OrderDocumentReader::getDocumentPositionTax_

#### Signature

```php
public function firstDocumentPositionTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionTax

#### Summary

_Seek to the next document position tax<br/>Returns true if another tax position is available, otherwise false<br/>You may use it together with OrderDocumentReader::getDocumentPositionTax_

#### Signature

```php
public function nextDocumentPositionTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionTax

#### Summary

_Get information about the sales tax that applies to the goods and services invoiced<br/>in the relevant invoice line_

#### Signature

```php
public function getDocumentPositionTax(
  ?string $categoryCode,
  ?string $typeCode,
  ?float $rateApplicablePercent,
  ?float $calculatedAmount,
  ?string $exemptionReason,
  ?string $exemptionReasonCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :heavy_check_mark: | <br/>Coded description of a sales tax category<br/>The code specifying the category to which this trade related tax, levy or duty applies, such as codes<br/>for "Exempt from Tax", "Standard Rate", "Free Export Item - Tax Not Charged". Reference United Nations Code List (UNCL) 5305.<br/>The following entries of UNTDID 5305  are used (further clarification between brackets):<br/> - Standard rate (Liable for  TAX in a standard way)<br/> - Zero rated goods (Liable for TAX with a percentage rate of zero)<br/> - Exempt from tax<br/> - VAT Reverse Charge (Reverse charge VAT/IGIC/IPSI rules apply)<br/> - VAT exempt for intra community supply of goods (VAT/IGIC/IPSI not levied due to Intra-community supply rules)<br/> - Free export item, tax not charged<br/> - Services outside scope of tax (Sale is not subject to TAX)<br/> - Canary Islands General Indirect Tax (Liable for IGIC tax)<br/> - Liable for IPSI (Ceuta/Melilla tax)
| typeCode | string | :heavy_check_mark: | <br/>The code specifying the type of trade related tax, levy or duty, such as a code for a Value Added Tax (VAT).<br/>Reference United Nations Code List (UNCL) 5153<br/>Value = VAT for VAT, ENV for Environmental, EXC for excise duty
| rateApplicablePercent | float | :heavy_check_mark: | <br/>The VAT rate, represented as percentage that applies to the ordered item.
| calculatedAmount | float | :heavy_check_mark: | <br/>A monetary value resulting from the calculation of this trade related tax, levy or duty.
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentReader__

### firstDocumentPositionAllowanceCharge

#### Summary

_Seek to the first allowance charge (on position level)<br/>Returns true if the first position is available, otherwise false<br/>You may use it together with OrderDocumentReader::getDocumentPositionAllowanceCharge_

#### Signature

```php
public function firstDocumentPositionAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionAllowanceCharge

#### Summary

_Seek to the next allowance charge (on position level)<br/>Returns true if another position is available, otherwise false<br/>You may use it together with OrderDocumentReader::getDocumentPositionAllowanceCharge_

#### Signature

```php
public function nextDocumentPositionAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionAllowanceCharge

#### Summary

_Get surcharges and discounts on position level_

#### Signature

```php
public function getDocumentPositionAllowanceCharge(
  ?float $actualAmount,
  ?bool $isCharge,
  ?float $calculationPercent,
  ?float $basisAmount,
  ?string $reasonCode,
  ?string $reason,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :heavy_check_mark: | <br/>The amount of an allowance, without VAT.
| isCharge | bool | :heavy_check_mark: | <br/>Indicator indicating whether the following data is for a charge or an allowance.
| calculationPercent | float | :heavy_check_mark: | <br/>The percentage that may be used, in conjunction with the order line allowance base amount,<br/>to calculate the order line allowance amount.
| basisAmount | float | :heavy_check_mark: | <br/>The base amount that may be used, in conjunction with the order line allowance percentage,<br/>to calculate the order line allowance amount.
| reasonCode | string | :heavy_check_mark: | <br/>The reason for the order line allowance, expressed as a code.<br/>Use entries of the UNTDID 5189 code list. The order line level allowance reason code and the order<br/>line level allowance reason shall indicate the same allowance reason.
| reason | string | :heavy_check_mark: | <br/>The reason for the order line allowance, expressed as text.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionLineSummation

#### Summary

_Get detailed information on item totals_

#### Signature

```php
public function getDocumentPositionLineSummation(
  ?float $lineTotalAmount,
  ?float $totalAllowanceChargeAmount,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineTotalAmount | float | :heavy_check_mark: | <br/>The total amount of the order line.<br/>The amount is “net” without VAT, i.e. inclusive of line level allowances and charges as well as other relevant taxes.
| totalAllowanceChargeAmount | float | :heavy_check_mark: | <br/>A monetary value of a total allowance and charge reported in this trade settlement line monetary summation.<br/>The amount is “net” without VAT, i.e. inclusive of line level allowances and charges as well as other relevant taxes.

#### Returns

Returns a value of type __\OrderDocumentReader__

### getDocumentPositionReceivableTradeAccountingAccount

#### Summary

_Set an AccountingAccount on position level_

#### Signature

```php
public function getDocumentPositionReceivableTradeAccountingAccount(
  ?string $id,
  ?string $typeCode,
): \OrderDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :heavy_check_mark: | <br/>The unique identifier for this trade accounting account.
| typeCode | string | :heavy_check_mark: | <br/>The code specifying the type of trade accounting account, such as<br/>general (main), secondary, cost accounting or budget account.

#### Returns

Returns a value of type __\OrderDocumentReader__
