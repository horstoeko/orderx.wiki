## Summary

Class representing the document builder for outgoing documents

## Methods

### createNew <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Creates a new OrderDocumentBuilder with profile $profile_

#### Signature

```php
public static function createNew(int $profileId): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| profileId | int | :x: |

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### initNewDocument

#### Summary

_Initialized a new document with profile settings_

#### Signature

```php
public function initNewDocument(): \OrderDocumentBuilder
{
}

```

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### getContent

#### Summary

_Write the content of a Oder object to a string_

#### Signature

```php
public function getContent(): string
{
}

```

#### Returns

Returns a value of type __string__

### getContentAsDomDocument

#### Summary

_Write the content of a Oder object to a DOMDocument instance_

#### Signature

```php
public function getContentAsDomDocument(): \DOMDocument
{
}

```

#### Returns

Returns a value of type __\DOMDocument__

### getContentAsDomXPath

#### Summary

_Write the content of a Oder object to a DOMXpath instance_

#### Signature

```php
public function getContentAsDomXPath(): \DOMXpath
{
}

```

#### Returns

Returns a value of type __\DOMXpath__

### writeFile

#### Summary

_Write the content of a Order object to a file_

#### Signature

```php
public function writeFile(string $xmlfilename): \OrderDocument
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlfilename | string | :x: |

#### Returns

Returns a value of type __\OrderDocument__

### setDocumentInformation

#### Summary

_Set main information about this document_

#### Signature

```php
public function setDocumentInformation(
  string $documentNo,
  string $documentTypeCode,
  DateTime $documentDate,
  string $documentCurrency,
  ?string $documentName = null,
  ?string $documentLanguageId = null,
  ?DateTime $documentEffectiveSpecifiedPeriod = null,
  ?string $documentPurposeCode = null,
  ?string $documentRequestedResponseTypeCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentNo | string | :x: | <br/>An identifier of a referenced purchase order, issued by the Buyer.
| documentTypeCode | string | :x: | <br/>A code specifying the functional type of the Order<br/>Commercial orders and credit notes are defined according the entries in UNTDID 1001<br/>Other entries of UNTDID 1001  with specific orders may be used if applicable.<br/> - 220 for Order<br/> - 230 for Order Change<br/> - 231 for Order Response
| documentDate | DateTime | :x: | <br/>The date when the document was issued by the buyer
| documentCurrency | string | :x: | <br/>The code for the order currency
| documentName | string | :heavy_check_mark: | <br/>The document type (free text)
| documentLanguageId | string | :heavy_check_mark: | <br/>A unique identifier for a language used in this exchanged document
| documentEffectiveSpecifiedPeriod | DateTime | :heavy_check_mark: | <br/>The specified period within which this exchanged document is effective
| documentPurposeCode | string | :heavy_check_mark: | <br/>The purpose, expressed as text, of this exchanged document<br/>-  7 : Duplicate<br/>-  9 : Original<br/>- 35 : Retransmission
| documentRequestedResponseTypeCode | string | :heavy_check_mark: | <br/>A code specifying a type of response requested for this exchanged document<br/>Value = AC to request an Order_Response

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentNo

#### Summary

_Short-Hand function for setting the document no._

#### Signature

```php
public function setDocumentNo(string $documentNo): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentNo | string | :x: |

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentName

#### Summary

_Short-Hand function for setting the document's name_

#### Signature

```php
public function setDocumentName(string $documentName): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentName | string | :x: |

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentTypeCode

#### Summary

_Short-Hand function for setting the document type_

#### Signature

```php
public function setDocumentTypeCode(string $documentTypeCode): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentTypeCode | string | :x: |

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentDate

#### Summary

_Short-Hand function for setting the document date_

#### Signature

```php
public function setDocumentDate(DateTime $documentDate): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentDate | DateTime | :x: |

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentCurrency

#### Summary

_Short-Hand function for setting the document's currency_

#### Signature

```php
public function setDocumentCurrency(string $documentCurrency): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentCurrency | string | :x: |

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentLanguageId

#### Summary

_Short-Hand function for setting the document's language_

#### Signature

```php
public function setDocumentLanguageId(string $documentLanguageId): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentLanguageId | string | :x: |

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentEffectiveSpecifiedPeriod

#### Summary

_Short-Hand function for setting the specified period within which this<br/>exchanged document is effective_

#### Signature

```php
public function setDocumentEffectiveSpecifiedPeriod(
  DateTime $effectiveSpecifiedPeriodFrom,
  DateTime $effectiveSpecifiedPeriodTo,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| effectiveSpecifiedPeriodFrom | DateTime | :x: | <br/>Effective Document Period Start Date (Order)
| effectiveSpecifiedPeriodTo | DateTime | :x: | <br/>Effective Document Period End Date (Order)

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPurposeCode

#### Summary

_Short-Hand function for setting the doocument's purpose code_

#### Signature

```php
public function setDocumentPurposeCode(string $documentPurposeCode): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentPurposeCode | string | :x: | <br/>The purpose, expressed as text, of this exchanged document.<br/>-  7 : Duplicate<br/>-  9 : Original<br/>- 35 : Retransmission

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentRequestedResponseTypeCode

#### Summary

_Short-Hand function for setting a code specifying a type of response<br/>requested for this exchanged document._

#### Signature

```php
public function setDocumentRequestedResponseTypeCode(
  string $documentRequestedResponseTypeCode,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentRequestedResponseTypeCode | string | :x: | <br/>Value = AC to request an Order_Response

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBusinessProcessSpecifiedDocumentContextParameter

#### Summary

_Set the documents business process specified document ontext parameter_

#### Signature

```php
public function setDocumentBusinessProcessSpecifiedDocumentContextParameter(
  string $businessProcessSpecifiedDocumentContextParameter,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| businessProcessSpecifiedDocumentContextParameter | string | :x: | <br/>Identifies the business process context in which the transaction appears,<br/>to enable the Buyer to process the Order in an appropriate way.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setIsDocumentCopy

#### Summary

_Mark document as a copy from the original one_

#### Signature

```php
public function setIsDocumentCopy(?bool $isDocumentCopy = null): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| isDocumentCopy | bool | :heavy_check_mark: | <br/>Is document a copy. If this parameter is not submitted the true is suggested

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setIsTestDocument

#### Summary

_Mark document as a test document_

#### Signature

```php
public function setIsTestDocument(?bool $isTestDocument = null): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| isTestDocument | bool | :heavy_check_mark: | <br/>Is document a test. If this parameter is not submitted the true is suggested

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentNote

#### Summary

_Add a note to the docuzment_

#### Signature

```php
public function addDocumentNote(
  string $content,
  ?string $subjectCode = null,
  ?string $contentCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :x: | Free text on the order<br/>A textual note that<br/>gives unstructured<br/>information that is<br/>relevant to the order<br/>as a whole.
| subjectCode | string | :heavy_check_mark: | Code to qualify the free text for the order<br/>The subject of the textual note in BT-22. To be chosen from the entries in UNTDID 4451
| contentCode | string | :heavy_check_mark: | Code to qualify the free text for the order<br/>To be chosen from the entries in UNTDID xxx

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentSummation

#### Summary

_Set the document money summation_

#### Signature

```php
public function setDocumentSummation(
  float $lineTotalAmount,
  ?float $grandTotalAmount = null,
  ?float $chargeTotalAmount = null,
  ?float $allowanceTotalAmount = null,
  ?float $taxBasisTotalAmount = null,
  ?float $taxTotalAmount = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineTotalAmount | float | :x: | Sum of the net amounts of all prder items<br/>Sum of all order line net amounts in the<br/>order.
| grandTotalAmount | float | :heavy_check_mark: | Total order amount including sales tax<br/>The total amount of the order with<br/>VAT.
| chargeTotalAmount | float | :heavy_check_mark: | Sum of the surcharges at document level<br/>Sum of all charges on document level in<br/>the order.
| allowanceTotalAmount | float | :heavy_check_mark: | Sum of the discounts at document level<br/>Sum of all allowances on document level in the order.
| taxBasisTotalAmount | float | :heavy_check_mark: | Total order amount excluding sales tax<br/>The total amount of the order without<br/>VAT.
| taxTotalAmount | float | :heavy_check_mark: | Total amount of the order tax, Total tax amount in the booking currency<br/>The total VAT amount for the order.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerReference

#### Summary

_Set the identifier defined by the Buyer (e.g. contact ID, department, office id, project code)._

#### Signature

```php
public function setDocumentBuyerReference(string $buyerreference): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerreference | string | :x: | <br/>An identifier assigned by the Buyer used for internal routing purposes

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentSeller

#### Summary

_Detailed information about the seller (=service provider)_

#### Signature

```php
public function setDocumentSeller(
  string $name,
  ?string $id = null,
  ?string $description = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | <br/>The full formal name by which the party is registered in the national registry of<br/>legal entities or as a Taxable person or otherwise trades as a person or persons.
| id | string | :heavy_check_mark: | <br/>An identification of the Party. The identification scheme identifier of the Party identifier.
| description | string | :heavy_check_mark: | <br/>Additional legal information relevant for the Paety.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentSellerGlobalId

#### Summary

_Add a global id for the seller_

___Notes__<br/><br/>- The Seller's ID identification scheme is a unique identifier<br/>  assigned to a seller by a global registration organization_

#### Signature

```php
public function addDocumentSellerGlobalId(string $globalID, string $globalIDType): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :x: | <br/>GloablID, if global identifier exists and can be stated in $globalIDType, ID else
| globalIDType | string | :x: | <br/>If used, the identification scheme identifier shall be chosen from the entries of the list published<br/>by the ISO/IEC 6523 maintenance agency

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentSellerTaxRegistration

#### Summary

_Set the seller's tax information_

#### Signature

```php
public function setDocumentSellerTaxRegistration(string $taxregtype, string $taxregid): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :x: | <br/>Scheme identifier for supplier VAT identifier
| taxregid | string | :x: | <br/>The Seller's VAT identifier (also known as Seller VAT identification number). VAT number prefixed by a country code.<br/>A VAT registered Supplier shall include his VAT ID, except when he uses a tax representative.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentSellerTaxRegistration

#### Summary

_Add additional tax information for the seller_

#### Signature

```php
public function addDocumentSellerTaxRegistration(string $taxregtype, string $taxregid): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :x: | <br/>Scheme identifier for supplier VAT identifier
| taxregid | string | :x: | <br/>The Seller's VAT identifier (also known as Seller VAT identification number). VAT number prefixed by a country code.<br/>A VAT registered Supplier shall include his VAT ID, except when he uses a tax representative.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentSellerAddress

#### Summary

_Sets detailed information on the business address of the seller_

#### Signature

```php
public function setDocumentSellerAddress(
  ?string $lineone = null,
  ?string $linetwo = null,
  ?string $linethree = null,
  ?string $postcode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subdivision = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentSellerLegalOrganisation

#### Summary

_Set Organization details_

#### Signature

```php
public function setDocumentSellerLegalOrganisation(
  ?string $legalorgid = null,
  ?string $legalorgtype = null,
  ?string $legalorgname = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentSellerContact

#### Summary

_Set detailed information on the seller's contact person_

#### Signature

```php
public function setDocumentSellerContact(
  ?string $contactpersonname = null,
  ?string $contactdepartmentname = null,
  ?string $contactphoneno = null,
  ?string $contactfaxno = null,
  ?string $contactemailadd = null,
  ?string $contacttypecode = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentSellerContact

#### Summary

_Add additional detailed information on the seller's contact person._

#### Signature

```php
public function addDocumentSellerContact(
  ?string $contactpersonname = null,
  ?string $contactdepartmentname = null,
  ?string $contactphoneno = null,
  ?string $contactfaxno = null,
  ?string $contactemailadd = null,
  ?string $contacttypecode = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentSellerElectronicAddress

#### Summary

_Set the universal communication info for the seller_

#### Signature

```php
public function setDocumentSellerElectronicAddress(
  ?string $uriType = null,
  ?string $uriId = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriType | string | :heavy_check_mark: | <br/>Identifies the electronic address to which the application level response to the order may be delivered.
| uriId | string | :heavy_check_mark: | <br/>The identification scheme identifier of the electronic address. The scheme identifier shall be chosen<br/>from a list to be maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyer

#### Summary

_Set information about the Buyer._

#### Signature

```php
public function setDocumentBuyer(
  string $name,
  ?string $id = null,
  ?string $description = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | <br/>The full formal name by which the party is registered in the national registry of<br/>legal entities or as a Taxable person or otherwise trades as a person or persons.
| id | string | :heavy_check_mark: | <br/>An identification of the Party. The identification scheme identifier of the Party identifier.
| description | string | :heavy_check_mark: | <br/>Additional legal information relevant for the Paety.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentBuyerGlobalId

#### Summary

_Add a global id for the buyer_

#### Signature

```php
public function addDocumentBuyerGlobalId(string $globalID, string $globalIDType): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :x: | <br/>The buyers's identifier identification scheme is an identifier uniquely assigned to a buyer by a<br/>global registration organization.
| globalIDType | string | :x: | <br/>If the identifier is used for the identification scheme, it must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerTaxRegistration

#### Summary

_Set detailed information on the buyers's tax information_

#### Signature

```php
public function setDocumentBuyerTaxRegistration(string $taxregtype, string $taxregid): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :x: | <br/>Scheme identifier for supplier VAT identifier
| taxregid | string | :x: | <br/>The Seller's VAT identifier (also known as Seller VAT identification number). VAT number prefixed by a country code.<br/>A VAT registered Supplier shall include his VAT ID, except when he uses a tax representative.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentBuyerTaxRegistration

#### Summary

_Add detailed information on the buyers's tax information_

#### Signature

```php
public function addDocumentBuyerTaxRegistration(string $taxregtype, string $taxregid): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :x: | <br/>Scheme identifier for supplier VAT identifier
| taxregid | string | :x: | <br/>The Seller's VAT identifier (also known as Seller VAT identification number). VAT number prefixed by a country code.<br/>A VAT registered Supplier shall include his VAT ID, except when he uses a tax representative.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerAddress

#### Summary

_Sets detailed information on the business address of the buyer_

#### Signature

```php
public function setDocumentBuyerAddress(
  ?string $lineone = null,
  ?string $linetwo = null,
  ?string $linethree = null,
  ?string $postcode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subdivision = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerLegalOrganisation

#### Summary

_Set legal organisation of the buyer party_

#### Signature

```php
public function setDocumentBuyerLegalOrganisation(
  ?string $legalorgid = null,
  ?string $legalorgtype = null,
  ?string $legalorgname = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerContact

#### Summary

_Set contact of the buyer party_

#### Signature

```php
public function setDocumentBuyerContact(
  ?string $contactpersonname = null,
  ?string $contactdepartmentname = null,
  ?string $contactphoneno = null,
  ?string $contactfaxno = null,
  ?string $contactemailadd = null,
  ?string $contacttypecode = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentBuyerContact

#### Summary

_Add additional contact of the buyer party. This only supported in the_

#### Signature

```php
public function addDocumentBuyerContact(
  ?string $contactpersonname = null,
  ?string $contactdepartmentname = null,
  ?string $contactphoneno = null,
  ?string $contactfaxno = null,
  ?string $contactemailadd = null,
  ?string $contacttypecode = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerElectronicAddress

#### Summary

_Set the universal communication info for the Buyer_

#### Signature

```php
public function setDocumentBuyerElectronicAddress(
  ?string $uriType = null,
  ?string $uriId = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriType | string | :heavy_check_mark: | <br/>Identifies the electronic address to which the application level response to the order may be delivered.
| uriId | string | :heavy_check_mark: | <br/>The identification scheme identifier of the electronic address. The scheme identifier shall be chosen<br/>from a list to be maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerRequisitioner

#### Summary

_Detailed information about the party who raises the Order originally on behalf of the Buyer_

#### Signature

```php
public function setDocumentBuyerRequisitioner(
  string $name,
  ?string $id = null,
  ?string $description = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | <br/>The full formal name by which the party is registered in the national registry of<br/>legal entities or as a Taxable person or otherwise trades as a person or persons.
| id | string | :heavy_check_mark: | <br/>An identification of the Party. The identification scheme identifier of the Party identifier.
| description | string | :heavy_check_mark: | <br/>Additional legal information relevant for the Paety.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentBuyerRequisitionerGlobalId

#### Summary

_Add a global id for the party who raises the Order originally on behalf of the buyer requisitioner_

#### Signature

```php
public function addDocumentBuyerRequisitionerGlobalId(string $globalID, string $globalIDType): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :x: | <br/>The buyer requisitioner's identifier identification scheme is an identifier uniquely assigned to a buyer requisitioner by a<br/>global registration organization.
| globalIDType | string | :x: | <br/>If the identifier is used for the identification scheme, it must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerRequisitionerTaxRegistration

#### Summary

_Set tax registration information of the party who raises the Order originally on behalf of the Buyer_

#### Signature

```php
public function setDocumentBuyerRequisitionerTaxRegistration(
  string $taxregtype,
  string $taxregid,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :x: | <br/>Scheme identifier for supplier VAT identifier
| taxregid | string | :x: | <br/>The Seller's VAT identifier (also known as Seller VAT identification number). VAT number prefixed by a country code.<br/>A VAT registered Supplier shall include his VAT ID, except when he uses a tax representative.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentBuyerRequisitionerTaxRegistration

#### Summary

_Add tax registration information of the party who raises the Order originally on behalf of the Buyer_

#### Signature

```php
public function addDocumentBuyerRequisitionerTaxRegistration(
  string $taxregtype,
  string $taxregid,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :x: | <br/>Scheme identifier for supplier VAT identifier
| taxregid | string | :x: | <br/>The Seller's VAT identifier (also known as Seller VAT identification number). VAT number prefixed by a country code.<br/>A VAT registered Supplier shall include his VAT ID, except when he uses a tax representative.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerRequisitionerAddress

#### Summary

_Sets detailed information of the party who raises the Order originally on behalf of the Buyer_

#### Signature

```php
public function setDocumentBuyerRequisitionerAddress(
  ?string $lineone = null,
  ?string $linetwo = null,
  ?string $linethree = null,
  ?string $postcode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subdivision = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerRequisitionerLegalOrganisation

#### Summary

_Set legal organisation of the party who raises the Order originally on behalf of the Buyer_

#### Signature

```php
public function setDocumentBuyerRequisitionerLegalOrganisation(
  ?string $legalorgid = null,
  ?string $legalorgtype = null,
  ?string $legalorgname = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerRequisitionerContact

#### Summary

_Set contact of the party who raises the Order originally on behalf of the Buyer_

#### Signature

```php
public function setDocumentBuyerRequisitionerContact(
  ?string $contactpersonname = null,
  ?string $contactdepartmentname = null,
  ?string $contactphoneno = null,
  ?string $contactfaxno = null,
  ?string $contactemailadd = null,
  ?string $contacttypecode = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentBuyerRequisitionerContact

#### Summary

_Add additional contact of the party who raises the Order originally on behalf of the Buyer_

#### Signature

```php
public function addDocumentBuyerRequisitionerContact(
  ?string $contactpersonname = null,
  ?string $contactdepartmentname = null,
  ?string $contactphoneno = null,
  ?string $contactfaxno = null,
  ?string $contactemailadd = null,
  ?string $contacttypecode = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerRequisitionerElectronicAddress

#### Summary

_Set the universal communication info for the buyer requisitioner_

#### Signature

```php
public function setDocumentBuyerRequisitionerElectronicAddress(
  ?string $uriType = null,
  ?string $uriId = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriType | string | :heavy_check_mark: | <br/>Identifies the electronic address to which the application level response to the order may be delivered.
| uriId | string | :heavy_check_mark: | <br/>The identification scheme identifier of the electronic address. The scheme identifier shall be chosen<br/>from a list to be maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentDeliveryTerms

#### Summary

_Set information on the delivery conditions_

#### Signature

```php
public function setDocumentDeliveryTerms(
  ?string $deliveryTypeCode = null,
  ?string $description = null,
  ?string $functionCode = null,
  ?string $relevantTradeLocationId = null,
  ?string $relevantTradeLocationName = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| deliveryTypeCode | string | :heavy_check_mark: | <br/>The code specifying the type of delivery for these trade delivery terms. To be chosen from the entries<br/>in UNTDID 4053 + INCOTERMS List<br/>- 1 : Delivery arranged by the supplier (Indicates that the supplier will arrange delivery of the goods).<br/>- 2 : Delivery arranged by logistic service provider (Code indicating that the logistic service provider has arranged the delivery of goods).<br/>- CFR : Cost and Freight (insert named port of destination)<br/>- CIF : Cost, Insurance and Freight (insert named port of destination)<br/>- CIP : Carriage and Insurance Paid to (insert named place of destination)<br/>- CPT : Carriage Paid To (insert named place of destination)<br/>- DAP : Delivered At Place (insert named place of destination)<br/>- DAT : Delivered At Terminal (insert named terminal at port or place of destination)<br/>- DDP : Delivered Duty Paid (insert named place of destination)<br/>- EXW : Ex Works (insert named place of delivery)<br/>- FAS : Free Alongside Ship (insert named port of shipment)<br/>- FCA : Free Carrier (insert named place of delivery)<br/>- FOB : Free On Board (insert named port of shipment)
| description | string | :heavy_check_mark: | <br/>A textual description of these trade delivery terms
| functionCode | string | :heavy_check_mark: | <br/>A code specifying a function of these trade delivery terms (Pick up,or delivered) To be chosen from the entries<br/>in UNTDID 4055
| relevantTradeLocationId | string | :heavy_check_mark: | <br/>The unique identifier of a country location used or referenced in trade.
| relevantTradeLocationName | string | :heavy_check_mark: | <br/>The name, expressed as text, of this location used or referenced in trade.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentSellerOrderReferencedDocument

#### Summary

_Set details of the associated order confirmation_

#### Signature

```php
public function setDocumentSellerOrderReferencedDocument(
  string $sellerOrderRefId,
  ?DateTime $sellerOrderRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| sellerOrderRefId | string | :x: | <br/>An identifier of a referenced Sales order, issued by the Seller
| sellerOrderRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Sales Order.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBuyerOrderReferencedDocument

#### Summary

_Set details of the related buyer order_

#### Signature

```php
public function setDocumentBuyerOrderReferencedDocument(
  string $buyerOrderRefId,
  ?DateTime $buyerOrderRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerOrderRefId | string | :x: | <br/>An identifier of a referenced purchase order, issued by the Buyer.
| buyerOrderRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Buyer Order.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentQuotationReferencedDocument

#### Summary

_Set details of the related quotation_

#### Signature

```php
public function setDocumentQuotationReferencedDocument(
  string $quotationRefId,
  ?DateTime $quotationRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| quotationRefId | string | :x: | <br/>An Identifier of a Quotation, issued by the Seller.
| quotationRefDate | DateTime | :heavy_check_mark: | <br/>Date of order

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentContractReferencedDocument

#### Summary

_Set details of the associated contract. The contract identifier should be unique in the context<br/>of the specific trading relationship and for a defined time period._

#### Signature

```php
public function setDocumentContractReferencedDocument(
  string $contractRefId,
  ?DateTime $contractRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contractRefId | string | :x: | <br/>The identification of a contract.
| contractRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Contract.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentContractReferencedDocument

#### Summary

_Add new details of the associated contract_

#### Signature

```php
public function addDocumentContractReferencedDocument(
  string $contractRefId,
  ?DateTime $contractRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contractRefId | string | :x: | <br/>The contract reference should be assigned once in the context of the specific trade relationship and for a<br/>defined period of time (contract number)
| contractRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Contract.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentRequisitionReferencedDocument

#### Summary

_Set details of a Requisition Document, issued by the Buyer or the Buyer Requisitioner_

#### Signature

```php
public function setDocumentRequisitionReferencedDocument(
  string $requisitionRefId,
  ?DateTime $requisitionRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| requisitionRefId | string | :x: | <br/>The identification of a Requisition Document, issued by the Buyer or the Buyer Requisitioner.
| requisitionRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Requisition.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentRequisitionReferencedDocument

#### Summary

_Add an addititonal Requisition Document, issued by the Buyer or the Buyer Requisitioner_

#### Signature

```php
public function addDocumentRequisitionReferencedDocument(
  string $requisitionRefId,
  ?DateTime $requisitionRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| requisitionRefId | string | :x: | <br/>The identification of a Requisition Document, issued by the Buyer or the Buyer Requisitioner.
| requisitionRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Requisition.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentAdditionalReferencedDocument

#### Summary

_Add an information about additional supporting documents substantiating the claims made in the order._

_The additional supporting documents can be used for both referencing a document number which is expected to be<br/>known by the receiver, an external document (referenced by a URL) or as an embedded document (such as a time<br/>report in pdf). The option to link to an external document will be needed, for example in the case of large<br/>attachments and/or when sensitive information, e.g. person-related services, has to be separated from the order itself._

#### Signature

```php
public function addDocumentAdditionalReferencedDocument(
  string $additionalRefTypeCode,
  ?string $additionalRefId,
  ?string $additionalRefURIID = null,
  mixed $additionalRefName = null,
  ?string $additionalRefRefTypeCode = null,
  ?DateTime $additionalRefDate = null,
  ?string $binarydatafilename = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| additionalRefTypeCode | string | :x: | <br/>Type of referenced document (See codelist UNTDID 1001)<br/> - Code 916 "reference paper" is used to reference the identification of the document on which the invoice is based<br/> - Code 50 "Price / sales catalog response" is used to reference the tender or the lot<br/> - Code 130 "invoice data sheet" is used to reference an identifier for an object specified by the seller.
| additionalRefId | string | :heavy_check_mark: | <br/>The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for<br/>an object on which the invoice is based, or an identifier of the document on which the invoice is based.
| additionalRefURIID | string | :heavy_check_mark: | <br/>The Uniform Resource Locator (URL) at which the external document is available. A means of finding the resource<br/>including the primary access method intended for it, e.g. http: // or ftp: //. The location of the external document<br/>must be used if the buyer needs additional information to support the amounts billed. External documents are not part<br/>of the invoice. Access to external documents can involve certain risks.
| additionalRefName | mixed | :x: | <br/>A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| additionalRefRefTypeCode | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the<br/>recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected<br/>from UNTDID 1153 in accordance with the code list entries.
| additionalRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Additional Document.
| binarydatafilename | string | :heavy_check_mark: | <br/>Contains a file name of an attachment document embedded as a binary object.<br/>Allowed mime codes:<br/>- application/pdf<br/>- image/png<br/>- image/jpeg<br/>- text/csv<br/>- application/vnd.openxmlformats<br/>- officedocument.spreadsheetml.sheet<br/>- application/vnd.oasis.opendocument. Spreadsheet

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentBlanketOrderReferencedDocument

#### Summary

_Set details of a blanket order referenced document_

#### Signature

```php
public function setDocumentBlanketOrderReferencedDocument(
  string $blanketOrderRefId,
  ?DateTime $blanketOrderRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| blanketOrderRefId | string | :x: | <br/>The identification of a Blanket Order, issued by the Buyer or the Buyer Requisitioner.
| blanketOrderRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Blanket Order.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentBlanketOrderReferencedDocument

#### Summary

_Add new details of a blanket order referenced document_

#### Signature

```php
public function addDocumentBlanketOrderReferencedDocument(
  string $blanketOrderRefId,
  ?DateTime $blanketOrderRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| blanketOrderRefId | string | :x: | <br/>The identification of a Blanket Order, issued by the Buyer or the Buyer Requisitioner.
| blanketOrderRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Blanket Order.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPreviousOrderChangeReferencedDocument

#### Summary

_Set details of a the Previous Order Change Document, issued by the Buyer or the Buyer Requisitioner._

#### Signature

```php
public function setDocumentPreviousOrderChangeReferencedDocument(
  string $prevOrderChangeRefId,
  ?DateTime $prevOrderChangeRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| prevOrderChangeRefId | string | :x: | <br/>The identification of a the Previous Order Change Document, issued by the Buyer or the Buyer Requisitioner.
| prevOrderChangeRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Previous Order Change.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPreviousOrderChangeReferencedDocument

#### Summary

_Add new details of a the Previous Order Change Document, issued by the Buyer or the Buyer Requisitioner._

#### Signature

```php
public function addDocumentPreviousOrderChangeReferencedDocument(
  string $prevOrderChangeRefId,
  ?DateTime $prevOrderChangeRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| prevOrderChangeRefId | string | :x: | <br/>The identification of a the Previous Order Change Document, issued by the Buyer or the Buyer Requisitioner.
| prevOrderChangeRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Previous Order Change.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPreviousOrderResponseReferencedDocument

#### Summary

_Set details of a the Previous Order Response Document, issued by the Seller._

#### Signature

```php
public function setDocumentPreviousOrderResponseReferencedDocument(
  string $prevOrderResponseRefId,
  ?DateTime $prevOrderResponseRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| prevOrderResponseRefId | string | :x: | <br/>The identification of a the Previous Order Response Document, issued by the Seller.
| prevOrderResponseRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Previous Order Response.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPreviousOrderResponseReferencedDocument

#### Summary

_Add new details of a the Previous Order Response Document, issued by the Seller._

#### Signature

```php
public function addDocumentPreviousOrderResponseReferencedDocument(
  string $prevOrderResponseRefId,
  ?DateTime $prevOrderResponseRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| prevOrderResponseRefId | string | :x: | <br/>The identification of a the Previous Order Response Document, issued by the Seller.
| prevOrderResponseRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this referenced Previous Order Response.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentProcuringProject

#### Summary

_Set the procuring project specified for this header trade agreement._

#### Signature

```php
public function setDocumentProcuringProject(
  string $procuringProjectId,
  string $procuringProjectName,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| procuringProjectId | string | :x: | <br/>The unique identifier of this procuring project.
| procuringProjectName | string | :x: | <br/>The name of this procuring project.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentUltimateCustomerOrderReferencedDocument

#### Summary

_Set the ultimate customer order referenced document (on document level)_

#### Signature

```php
public function setDocumentUltimateCustomerOrderReferencedDocument(
  ?string $ultimateCustomerOrderRefId = null,
  ?DateTime $ultimateCustomerOrderRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| ultimateCustomerOrderRefId | string | :heavy_check_mark: | <br/>Ultimate Customer Order Referenced Doc ID applied to this line
| ultimateCustomerOrderRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this Ultimate Customer Order Referenced Doc.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentUltimateCustomerOrderReferencedDocument

#### Summary

_Add an additional ultimate customer order referenced document (on document level)_

#### Signature

```php
public function addDocumentUltimateCustomerOrderReferencedDocument(
  ?string $ultimateCustomerOrderRefId = null,
  ?DateTime $ultimateCustomerOrderRefDate = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| ultimateCustomerOrderRefId | string | :heavy_check_mark: | <br/>Ultimate Customer Order Referenced Doc ID applied to this line
| ultimateCustomerOrderRefDate | DateTime | :heavy_check_mark: | <br/>The formatted date or date time for the issuance of this Ultimate Customer Order Referenced Doc.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentShipTo

#### Summary

_Set information about the Ship-To-Party<br/>The Ship-To-Party provides information about where and when the goods and services ordered are delivered._

#### Signature

```php
public function setDocumentShipTo(
  string $name,
  ?string $id = null,
  ?string $description = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | <br/>The name of the party to which the goods and services are delivered.
| id | string | :heavy_check_mark: | <br/>An identification of the Party.<br/>If no scheme is specified, it should be known by Buyer and Seller, e.g. a previously exchanged Buyer or Seller assigned identifier.<br/>If used, the identification scheme shall be chosen from the entries of the list published by the ISO/IEC 6523 maintenance agency.
| description | string | :heavy_check_mark: | <br/>Additional legal information relevant for the Paety.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentShipToGlobalId

#### Summary

_Add a global id for the Ship-to Trade Party_

#### Signature

```php
public function addDocumentShipToGlobalId(string $globalID, string $globalIDType): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :x: | <br/>GloablID, if global identifier exists and can be stated in @schemeID
| globalIDType | string | :x: | <br/>Scheme identifier of the identifier of the party<br/>If used, the identification scheme identifier shall be chosen from the entries of the list published<br/>by the ISO/IEC 6523 maintenance agency.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentShipToTaxRegistration

#### Summary

_Set Tax registration to Ship-To Trade party_

#### Signature

```php
public function setDocumentShipToTaxRegistration(string $taxregtype, string $taxregid): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :x: | <br/>Scheme identifier for supplier VAT identifier
| taxregid | string | :x: | <br/>The Seller's VAT identifier (also known as Seller VAT identification number). VAT number prefixed by a country code.<br/>A VAT registered Supplier shall include his VAT ID, except when he uses a tax representative.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentShipToTaxRegistration

#### Summary

_Add Tax registration to Ship-To Trade party_

#### Signature

```php
public function addDocumentShipToTaxRegistration(string $taxregtype, string $taxregid): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :x: | <br/>Scheme identifier for Ship-To VAT Identifier<br/> - Value = "VA" for VAT ID<br/> - Value = "FC" for local Tax ID
| taxregid | string | :x: | <br/>The Ship-To's VAT identifier (also known as Buyer VAT identification number).<br/>VAT number prefixed by a country code based on EN ISO 3166-1 "Codes for the representation of names of<br/>countries and their subdivisions"

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentShipToAddress

#### Summary

_Set the postal address of the Ship-To party_

#### Signature

```php
public function setDocumentShipToAddress(
  ?string $lineone = null,
  ?string $linetwo = null,
  ?string $linethree = null,
  ?string $postcode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subdivision = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentShipToLegalOrganisation

#### Summary

_Set legal organisation of the Ship-To party_

#### Signature

```php
public function setDocumentShipToLegalOrganisation(
  ?string $legalorgid = null,
  ?string $legalorgtype = null,
  ?string $legalorgname = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentShipToContact

#### Summary

_Set contact of the Ship-To party_

#### Signature

```php
public function setDocumentShipToContact(
  ?string $contactpersonname = null,
  ?string $contactdepartmentname = null,
  ?string $contactphoneno = null,
  ?string $contactfaxno = null,
  ?string $contactemailadd = null,
  ?string $contacttypecode = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentShipToContact

#### Summary

_Add a contact to the Ship-To party._

#### Signature

```php
public function addDocumentShipToContact(
  ?string $contactpersonname = null,
  ?string $contactdepartmentname = null,
  ?string $contactphoneno = null,
  ?string $contactfaxno = null,
  ?string $contactemailadd = null,
  ?string $contactTypeCpde = null,
): \OrderDocumentBuilder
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
| contactTypeCpde | string | :heavy_check_mark: | <br/>The code specifying the type of trade contact. To be chosen from the entries in UNTDID 3139

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentShipToElectronicAddress

#### Summary

_Get the universal communication info for the Ship-To Trade Party_

#### Signature

```php
public function setDocumentShipToElectronicAddress(
  ?string $uriType = null,
  ?string $uriId = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriType | string | :heavy_check_mark: | <br/>Identifies the electronic address to which the application level response to the order may be delivered.
| uriId | string | :heavy_check_mark: | <br/>The identification scheme identifier of the electronic address. The scheme identifier shall be chosen<br/>from a list to be maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentShipFrom

#### Summary

_Set information about the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function setDocumentShipFrom(
  string $name,
  ?string $id = null,
  ?string $description = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | <br/>The full formal name by which the party is registered in the national registry of<br/>legal entities or as a Taxable person or otherwise trades as a person or persons.
| id | string | :heavy_check_mark: | <br/>An identification of the Party. The identification scheme identifier of the Party identifier.
| description | string | :heavy_check_mark: | <br/>Additional legal information relevant for the Paety.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentShipFromGlobalId

#### Summary

_Add a global id to the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function addDocumentShipFromGlobalId(string $globalID, string $globalIDType): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :x: | <br/>Global identifier of the goods recipient
| globalIDType | string | :x: | <br/>Type of global identification number, must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentShipFromTaxRegistration

#### Summary

_Set Tax registration of the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function setDocumentShipFromTaxRegistration(string $taxregtype, string $taxregid): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :x: | <br/>Scheme identifier for supplier VAT identifier
| taxregid | string | :x: | <br/>The Seller's VAT identifier (also known as Seller VAT identification number). VAT number prefixed by a country code.<br/>A VAT registered Supplier shall include his VAT ID, except when he uses a tax representative.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentShipFromTaxRegistration

#### Summary

_Add an additional Tax registration to the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function addDocumentShipFromTaxRegistration(string $taxregtype, string $taxregid): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :x: | <br/>Scheme identifier for supplier VAT identifier
| taxregid | string | :x: | <br/>The Seller's VAT identifier (also known as Seller VAT identification number). VAT number prefixed by a country code.<br/>A VAT registered Supplier shall include his VAT ID, except when he uses a tax representative.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentShipFromAddress

#### Summary

_Sets the postal address of the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function setDocumentShipFromAddress(
  ?string $lineone = null,
  ?string $linetwo = null,
  ?string $linethree = null,
  ?string $postcode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subdivision = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentShipFromLegalOrganisation

#### Summary

_Set legal organisation of the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function setDocumentShipFromLegalOrganisation(
  ?string $legalorgid = null,
  ?string $legalorgtype = null,
  ?string $legalorgname = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal registration of the party. In particular,<br/>the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentShipFromContact

#### Summary

_Set contact of the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function setDocumentShipFromContact(
  ?string $contactpersonname = null,
  ?string $contactdepartmentname = null,
  ?string $contactphoneno = null,
  ?string $contactfaxno = null,
  ?string $contactemailadd = null,
  ?string $contacttypecode = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentShipFromContact

#### Summary

_Add an additional contact to the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function addDocumentShipFromContact(
  ?string $contactpersonname = null,
  ?string $contactdepartmentname = null,
  ?string $contactphoneno = null,
  ?string $contactfaxno = null,
  ?string $contactemailadd = null,
  ?string $contacttypecode = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentShipFromElectronicAddress

#### Summary

_Set the universal communication info for the party from which the goods and services are delivered or picked up_

#### Signature

```php
public function setDocumentShipFromElectronicAddress(
  ?string $uriType = null,
  ?string $uriId = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriType | string | :heavy_check_mark: | <br/>Identifies the electronic address to which the application level response to the order may be delivered.
| uriId | string | :heavy_check_mark: | <br/>The identification scheme identifier of the electronic address. The scheme identifier shall be chosen<br/>from a list to be maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentRequestedDeliverySupplyChainEvent

#### Summary

_Set the requested date or period on which delivery is requested_

#### Signature

```php
public function setDocumentRequestedDeliverySupplyChainEvent(
  ?DateTime $occurrenceDateTime = null,
  ?DateTime $startDateTime = null,
  ?DateTime $endDateTime = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentRequestedDeliverySupplyChainEvent

#### Summary

_Add an additional requested date or period on which delivery is requested_

#### Signature

```php
public function addDocumentRequestedDeliverySupplyChainEvent(
  ?DateTime $occurrenceDateTime = null,
  ?DateTime $startDateTime = null,
  ?DateTime $endDateTime = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentRequestedDespatchSupplyChainEvent

#### Summary

_Set the requested date or period on which Pick up is requested_

#### Signature

```php
public function setDocumentRequestedDespatchSupplyChainEvent(
  ?DateTime $occurrenceDateTime = null,
  ?DateTime $startDateTime = null,
  ?DateTime $endDateTime = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentRequestedDespatchSupplyChainEvent

#### Summary

_Add an additional requested date or period on which Pick up is requested_

#### Signature

```php
public function addDocumentRequestedDespatchSupplyChainEvent(
  ?DateTime $occurrenceDateTime = null,
  ?DateTime $startDateTime = null,
  ?DateTime $endDateTime = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentInvoicee

#### Summary

_Set detailed information on the Party to which the invoice must be sent_

#### Signature

```php
public function setDocumentInvoicee(
  string $name,
  ?string $id = null,
  ?string $description = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | <br/>The full formal name by which the party is registered in the national registry of<br/>legal entities or as a Taxable person or otherwise trades as a person or persons.
| id | string | :heavy_check_mark: | <br/>An identification of the Party. The identification scheme identifier of the Party identifier.
| description | string | :heavy_check_mark: | <br/>Additional legal information relevant for the Paety.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentInvoiceeGlobalId

#### Summary

_Add a global id for the Party to which the invoice must be sent_

#### Signature

```php
public function addDocumentInvoiceeGlobalId(string $globalID, string $globalIDType): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :x: | <br/>Global identification number
| globalIDType | string | :x: | <br/>Type of global identification number, must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentInvoiceeTaxRegistration

#### Summary

_Set Tax registration to the Party to which the invoice must be sent_

#### Signature

```php
public function setDocumentInvoiceeTaxRegistration(string $taxregtype, string $taxregid): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :x: | <br/>Scheme identifier for supplier VAT identifier
| taxregid | string | :x: | <br/>The Seller's VAT identifier (also known as Seller VAT identification number). VAT number prefixed by a country code.<br/>A VAT registered Supplier shall include his VAT ID, except when he uses a tax representative.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentInvoiceeTaxRegistration

#### Summary

_Add an additional Tax registration to the Party to which the invoice must be sent_

#### Signature

```php
public function addDocumentInvoiceeTaxRegistration(string $taxregtype, string $taxregid): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :x: | <br/>Scheme identifier for supplier VAT identifier
| taxregid | string | :x: | <br/>The Seller's VAT identifier (also known as Seller VAT identification number). VAT number prefixed by a country code.<br/>A VAT registered Supplier shall include his VAT ID, except when he uses a tax representative.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentInvoiceeAddress

#### Summary

_Sets the postal address of the Party to which the invoice must be sent_

#### Signature

```php
public function setDocumentInvoiceeAddress(
  ?string $lineone = null,
  ?string $linetwo = null,
  ?string $linethree = null,
  ?string $postcode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subdivision = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentInvoiceeLegalOrganisation

#### Summary

_Set legal organisation of the Party to which the invoice must be sent_

#### Signature

```php
public function setDocumentInvoiceeLegalOrganisation(
  ?string $legalorgid = null,
  ?string $legalorgtype = null,
  ?string $legalorgname = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal registration of the party. In particular,<br/>the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentInvoiceeContact

#### Summary

_Set contact of the Party to which the invoice must be sent_

#### Signature

```php
public function setDocumentInvoiceeContact(
  ?string $contactpersonname = null,
  ?string $contactdepartmentname = null,
  ?string $contactphoneno = null,
  ?string $contactfaxno = null,
  ?string $contactemailadd = null,
  ?string $contacttypecode = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentInvoiceeContact

#### Summary

_Add an additional contact to the Party to which the invoice must be sent_

#### Signature

```php
public function addDocumentInvoiceeContact(
  ?string $contactpersonname = null,
  ?string $contactdepartmentname = null,
  ?string $contactphoneno = null,
  ?string $contactfaxno = null,
  ?string $contactemailadd = null,
  ?string $contacttypecode = null,
): void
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

### setDocumentInvoiceeElectronicAddress

#### Summary

_Set the universal communication info for the Party to which the invoice must be sent_

#### Signature

```php
public function setDocumentInvoiceeElectronicAddress(
  ?string $uriType = null,
  ?string $uriId = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriType | string | :heavy_check_mark: | <br/>Identifies the electronic address to which the application level response to the order may be delivered.
| uriId | string | :heavy_check_mark: | <br/>The identification scheme identifier of the electronic address. The scheme identifier shall be chosen<br/>from a list to be maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPaymentMean

#### Summary

_Set detailed information on the payment method_

#### Signature

```php
public function setDocumentPaymentMean(
  string $paymentMeansCode,
  ?string $paymentMeansInformation = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| paymentMeansCode | string | :x: | <br/>The means, expressed as code, for how a payment is expected to be or has been settled.<br/>Entries from the UNTDID 4461 code list  shall be used. Distinction should be made between<br/>SEPA and non-SEPA payments, and between credit payments, direct debits, card payments and<br/>other instruments.
| paymentMeansInformation | string | :heavy_check_mark: | <br/>Such as cash, credit transfer, direct debit, credit card, etc.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPaymentMean

#### Summary

_Add additional information on the payment method_

#### Signature

```php
public function addDocumentPaymentMean(
  string $paymentMeansCode,
  ?string $paymentMeansInformation = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| paymentMeansCode | string | :x: | <br/>The means, expressed as code, for how a payment is expected to be or has been settled.<br/>Entries from the UNTDID 4461 code list  shall be used. Distinction should be made between<br/>SEPA and non-SEPA payments, and between credit payments, direct debits, card payments and<br/>other instruments.
| paymentMeansInformation | string | :heavy_check_mark: | <br/>Such as cash, credit transfer, direct debit, credit card, etc.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPaymentTerm

#### Summary

_Add a payment term_

#### Signature

```php
public function setDocumentPaymentTerm(string $paymentTermsDescription): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| paymentTermsDescription | string | :x: | <br/>A text description of the payment terms that apply to the payment amount due (including a<br/>description of possible penalties). Note: This element can contain multiple lines and<br/>multiple conditions.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPaymentTerm

#### Summary

_Add an additional payment term_

#### Signature

```php
public function addDocumentPaymentTerm(string $paymentTermsDescription): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| paymentTermsDescription | string | :x: | <br/>A text description of the payment terms that apply to the payment amount due (including a<br/>description of possible penalties). Note: This element can contain multiple lines and<br/>multiple conditions.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentTax

#### Summary

_Add a VAT breakdown (at document level)_

#### Signature

```php
public function addDocumentTax(
  string $categoryCode,
  string $typeCode,
  float $basisAmount,
  float $calculatedAmount,
  ?float $rateApplicablePercent = null,
  ?string $exemptionReason = null,
  ?string $exemptionReasonCode = null,
  ?float $lineTotalBasisAmount = null,
  ?float $allowanceChargeBasisAmount = null,
  ?string $dueDateTypeCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| typeCode | string | :x: | <br/>Coded description of a sales tax category. Note: Fixed value = "VAT"
| basisAmount | float | :x: | <br/>Tax base amount, Each sales tax breakdown must show a category-specific tax base amount.
| calculatedAmount | float | :x: | <br/>The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying<br/>the amount to be taxed according to the sales tax category by the sales tax rate applicable<br/>for the sales tax category concerned
| rateApplicablePercent | float | :heavy_check_mark: | <br/>The sales tax rate, expressed as the percentage applicable to the sales tax category in<br/>question. Note: The code of the sales tax category and the category-specific sales tax rate<br/>must correspond to one another. The value to be given is the percentage. For example, the<br/>value 20 is given for 20% (and not 0.2)
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.
| lineTotalBasisAmount | float | :heavy_check_mark: | <br/>Tax rate goods amount
| allowanceChargeBasisAmount | float | :heavy_check_mark: | <br/>Total amount of surcharges and deductions of the tax rate at document level
| dueDateTypeCode | string | :heavy_check_mark: | <br/>The code for the date on which sales tax becomes relevant for the seller and the buyer.<br/>The code must distinguish between the following entries from UNTDID 2005:<br/> - date of issue of the invoice document<br/> - actual delivery date<br/> - Date of payment.<br/><br/>The VAT Collection Date Code is used when the VAT Collection Date is not known for VAT purposes<br/>when the invoice is issued.<br/><br/>The semantic values cited in the standard, which are represented by the values 3, 35, 432 in<br/>UNTDID2005, are mapped to the following values of UNTDID2475, which is the relevant code list<br/>supported by CII 16B:<br/> - 5: date of issue of the invoice<br/> - 29: Delivery date, current status<br/> - 72: Paid to date<br/><br/>In Germany, the date of delivery and service is decisive.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentTaxSimple

#### Summary

_Add a VAT breakdown (at document level) in a more simple way_

#### Signature

```php
public function addDocumentTaxSimple(
  string $categoryCode,
  string $typeCode,
  float $basisAmount,
  float $calculatedAmount,
  ?float $rateApplicablePercent = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| typeCode | string | :x: | <br/>Coded description of a sales tax category. Note: Fixed value = "VAT"
| basisAmount | float | :x: | <br/>Tax base amount, Each sales tax breakdown must show a category-specific tax base amount.
| calculatedAmount | float | :x: | <br/>The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying<br/>the amount to be taxed according to the sales tax category by the sales tax rate applicable<br/>for the sales tax category concerned
| rateApplicablePercent | float | :heavy_check_mark: | <br/>The sales tax rate, expressed as the percentage applicable to the sales tax category in<br/>question. Note: The code of the sales tax category and the category-specific sales tax rate<br/>must correspond to one another. The value to be given is the percentage. For example, the<br/>value 20 is given for 20% (and not 0.2)

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentAllowanceCharge

#### Summary

_Set information about surcharges and charges applicable to the bill as a whole, Deductions,<br/>such as for withheld taxes may also be specified in this group_

#### Signature

```php
public function setDocumentAllowanceCharge(
  float $actualAmount,
  bool $isCharge,
  ?string $taxCategoryCode = null,
  ?string $taxTypeCode = null,
  ?float $rateApplicablePercent = null,
  ?float $sequence = null,
  ?float $calculationPercent = null,
  ?float $basisAmount = null,
  ?float $basisQuantity = null,
  ?string $basisQuantityUnitCode = null,
  ?string $reasonCode = null,
  ?string $reason = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | <br/>Amount of the surcharge or discount at document level
| isCharge | bool | :x: | <br/>Switch that indicates whether the following data refer to an surcharge or a discount, true means that<br/>this an charge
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentAllowanceCharge

#### Summary

_Add additional information about surcharges and charges applicable to the bill as a whole, Deductions,<br/>such as for withheld taxes may also be specified in this group_

#### Signature

```php
public function addDocumentAllowanceCharge(
  float $actualAmount,
  bool $isCharge,
  ?string $taxCategoryCode = null,
  ?string $taxTypeCode = null,
  ?float $rateApplicablePercent = null,
  ?float $sequence = null,
  ?float $calculationPercent = null,
  ?float $basisAmount = null,
  ?float $basisQuantity = null,
  ?string $basisQuantityUnitCode = null,
  ?string $reasonCode = null,
  ?string $reason = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: |
| isCharge | bool | :x: |
| taxCategoryCode | string | :heavy_check_mark: |
| taxTypeCode | string | :heavy_check_mark: |
| rateApplicablePercent | float | :heavy_check_mark: |
| sequence | float | :heavy_check_mark: |
| calculationPercent | float | :heavy_check_mark: |
| basisAmount | float | :heavy_check_mark: |
| basisQuantity | float | :heavy_check_mark: |
| basisQuantityUnitCode | string | :heavy_check_mark: |
| reasonCode | string | :heavy_check_mark: |
| reason | string | :heavy_check_mark: |

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentReceivableSpecifiedTradeAccountingAccount

#### Summary

_Set an AccountingAccount_

#### Signature

```php
public function setDocumentReceivableSpecifiedTradeAccountingAccount(
  string $id,
  ?string $typeCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | <br/>A textual value that specifies where to book the relevant data into the Buyer's financial accounts.
| typeCode | string | :heavy_check_mark: | <br/>The code specifying the type of trade accounting account, such as general (main), secondary, cost accounting or budget account.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addNewPosition

#### Summary

_Adds a new position (line) to document_

#### Signature

```php
public function addNewPosition(string $lineid, ?string $lineStatusCode = null): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineid | string | :x: | <br/>A unique identifier for the relevant item within the invoice (item number)
| lineStatusCode | string | :heavy_check_mark: | <br/>The code specifying the status of this document line<br/>To be chosen from the entries in UNTDID 1229, in particular:<br/> -  1 : Order line ADDED<br/> -  3 : Order line CHANGED<br/> -  5 : Order line ACCEPTED WITHOUT AMENDMENT<br/> -  6 : Order line ACCEPTED WITH AMENDMENT<br/> -  7 : Order line NOT ACCEPTED<br/> - 42 : Order line ALREADY DELIVERED

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### removeLatestPosition

#### Summary

_Remove the latest position_

#### Signature

```php
public function removeLatestPosition(): \OrderDocumentBuilder
{
}

```

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionNote

#### Summary

_Add detailed information on the free text on the position_

#### Signature

```php
public function setDocumentPositionNote(
  string $content,
  ?string $contentCode = null,
  ?string $subjectCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :x: | <br/>A free text that contains unstructured information that is relevant to the invoice item
| contentCode | string | :heavy_check_mark: | <br/>Text modules agreed bilaterally, which are transmitted here as code.
| subjectCode | string | :heavy_check_mark: | <br/>Free text for the position (code for the type)<br/>__Codelist:__ UNTDID 4451

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionProductDetails

#### Summary

_Set product details to the last created position (line) in the document_

#### Signature

```php
public function setDocumentPositionProductDetails(
  ?string $name = null,
  ?string $description = null,
  ?string $sellerAssignedID = null,
  ?string $buyerAssignedID = null,
  ?string $globalIDType = null,
  ?string $globalID = null,
  ?string $batchId = null,
  ?string $brandName = null,
): \OrderDocumentBuilder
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
| globalIDType | string | :heavy_check_mark: | <br/>Identifiant du schéma de l'identifiant standard de l'article<br/>The identification scheme shall be identified from the entries of the list published by the ISO/IEC 6523 maintenance agency.
| globalID | string | :heavy_check_mark: | <br/>An item identifier based on a registered scheme.
| batchId | string | :heavy_check_mark: | <br/>A batch identifier for this item.
| brandName | string | :heavy_check_mark: | <br/>The brand name, expressed as text, for this item.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionProductCharacteristic

#### Summary

_Set (single) extra characteristics to the formerly added product._

_Contains information about the characteristics of the goods and services invoiced_

#### Signature

```php
public function setDocumentPositionProductCharacteristic(
  string $description,
  string $value,
  ?string $typecode = null,
  ?float $measureValue = null,
  ?string $measureUnitCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :x: | <br/>The name of the attribute or property of the product such as "Colour"
| value | string | :x: | <br/>The value of the attribute or property of the product such as "Red"
| typecode | string | :heavy_check_mark: | <br/>Type of product property (code). The codes must be taken from the<br/>UNTDID 6313 codelist. Available only in the Extended-Profile
| measureValue | float | :heavy_check_mark: | <br/>A measure of a value for this product characteristic.
| measureUnitCode | string | :heavy_check_mark: | <br/>A unit for the measure value for this product characteristic. To be chosen from the entries in UNTDID xxx

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionProductCharacteristic

#### Summary

_Add extra characteristics to the formerly added product._

_Contains information about the characteristics of the goods and services invoiced_

#### Signature

```php
public function addDocumentPositionProductCharacteristic(
  string $description,
  string $value,
  ?string $typecode = null,
  ?float $measureValue = null,
  ?string $measureUnitCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :x: | <br/>The name of the attribute or property of the product such as "Colour"
| value | string | :x: | <br/>The value of the attribute or property of the product such as "Red"
| typecode | string | :heavy_check_mark: | <br/>Type of product property (code). The codes must be taken from the<br/>UNTDID 6313 codelist. Available only in the Extended-Profile
| measureValue | float | :heavy_check_mark: | <br/>A measure of a value for this product characteristic.
| measureUnitCode | string | :heavy_check_mark: | <br/>A unit for the measure value for this product characteristic. To be chosen from the entries in UNTDID xxx

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionProductClassification

#### Summary

_Set detailed information on product classification_

#### Signature

```php
public function setDocumentPositionProductClassification(
  string $classCode,
  ?string $className = null,
  ?string $listID = null,
  ?string $listVersionID = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| classCode | string | :x: | <br/>A code for classifying the item by its type or nature.<br/>Classification codes are used to allow grouping of similar items for a various purposes e.g.<br/>public procurement (CPV), e-Commerce (UNSPSC) etc. The identification scheme shall be chosen<br/>from the entries in UNTDID 7143
| className | string | :heavy_check_mark: | <br/>A class name, expressed as text, for this product classification
| listID | string | :heavy_check_mark: | <br/>The identification scheme identifier of Item classification identifier<br/>Identification scheme must be chosen among the values available in UNTDID 7143
| listVersionID | string | :heavy_check_mark: | <br/>Scheme version identifier

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionProductClassification

#### Summary

_Add one more detailed information on product classification_

#### Signature

```php
public function addDocumentPositionProductClassification(
  string $classCode,
  ?string $className = null,
  ?string $listID = null,
  ?string $listVersionID = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| classCode | string | :x: | <br/>A code for classifying the item by its type or nature.<br/>Classification codes are used to allow grouping of similar items for a various purposes e.g.<br/>public procurement (CPV), e-Commerce (UNSPSC) etc. The identification scheme shall be chosen<br/>from the entries in UNTDID 7143
| className | string | :heavy_check_mark: | <br/>A class name, expressed as text, for this product classification
| listID | string | :heavy_check_mark: | <br/>The identification scheme identifier of Item classification identifier<br/>Identification scheme must be chosen among the values available in UNTDID 7143
| listVersionID | string | :heavy_check_mark: | <br/>Scheme version identifier

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionProductInstance

#### Summary

_Set the unique batch identifier for this trade product instance and<br/>the unique supplier assigned serial identifier for this trade product instance._

#### Signature

```php
public function setDocumentPositionProductInstance(
  ?string $batchID = null,
  ?string $serialId = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| batchID | string | :heavy_check_mark: | <br/>The unique batch identifier for this trade product instance
| serialId | string | :heavy_check_mark: | <br/>The unique supplier assigned serial identifier for this trade product instance.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionProductInstance

#### Summary

_Add a new unique batch identifier for this trade product instance and<br/>the unique supplier assigned serial identifier for this trade product instance._

#### Signature

```php
public function addDocumentPositionProductInstance(
  ?string $batchID = null,
  ?string $serialId = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| batchID | string | :heavy_check_mark: | <br/>The unique batch identifier for this trade product instance
| serialId | string | :heavy_check_mark: | <br/>The unique supplier assigned serial identifier for this trade product instance.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionSupplyChainPackaging

#### Summary

_Specify the supply chain packaging_

#### Signature

```php
public function setDocumentPositionSupplyChainPackaging(
  ?string $typeCode = null,
  ?float $width = null,
  ?string $widthUnitCode = null,
  ?float $length = null,
  ?string $lengthUnitCode = null,
  ?float $height = null,
  ?string $heightUnitCode = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionProductOriginTradeCountry

#### Summary

_Set information on the product origin_

#### Signature

```php
public function setDocumentPositionProductOriginTradeCountry(string $country): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| country | string | :x: | <br/>The code identifying the country from which the item originates.<br/>The lists of valid countries are registered with the EN ISO 3166-1 Maintenance agency, “Codes for the<br/>representation of names of countries and their subdivisions”.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionProductReferencedDocument

#### Summary

_Set an additional product reference document at position level_

#### Signature

```php
public function setDocumentPositionProductReferencedDocument(
  ?string $issuerassignedid = null,
  ?string $typecode = null,
  ?string $uriid = null,
  ?string $name = null,
  ?string $binarydatafilename = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>The unique issuer assigned identifier for this referenced document.
| typecode | string | :heavy_check_mark: | <br/>The code specifying the type of referenced document.<br/>To be chosen from the entries in UNTDID 1001
| uriid | string | :heavy_check_mark: | <br/>The unique Uniform Resource Identifier (URI) for this referenced document.
| name | string | :heavy_check_mark: | <br/>A name, expressed as text, for this referenced document.
| binarydatafilename | string | :heavy_check_mark: | <br/>A binary object that is attached or otherwise appended to this referenced document.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionProductReferencedDocument

#### Summary

_Add an additional product reference document at position level_

#### Signature

```php
public function addDocumentPositionProductReferencedDocument(
  ?string $issuerassignedid = null,
  ?string $typecode = null,
  ?string $uriid = null,
  ?string $name = null,
  ?string $binarydatafilename = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>The unique issuer assigned identifier for this referenced document.
| typecode | string | :heavy_check_mark: | <br/>The code specifying the type of referenced document.<br/>To be chosen from the entries in UNTDID 1001
| uriid | string | :heavy_check_mark: | <br/>The unique Uniform Resource Identifier (URI) for this referenced document.
| name | string | :heavy_check_mark: | <br/>A name, expressed as text, for this referenced document.
| binarydatafilename | string | :heavy_check_mark: | <br/>A binary object that is attached or otherwise appended to this referenced document.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionAdditionalReferencedDocument

#### Summary

_Add an additional Document reference on a position_

#### Signature

```php
public function addDocumentPositionAdditionalReferencedDocument(
  ?string $issuerassignedid = null,
  ?string $typecode = null,
  ?string $uriid = null,
  ?string $lineid = null,
  ?string $name = null,
  ?string $reftypecode = null,
  ?DateTime $issueddate = null,
  ?string $binarydatafilename = null,
): \OrderDocumentBuilder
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
| binarydatafilename | string | :heavy_check_mark: | <br/>Contains a file name of an attachment document embedded as a binary object

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionBuyerOrderReferencedDocument

#### Summary

_Set details of the related buyer order position_

#### Signature

```php
public function setDocumentPositionBuyerOrderReferencedDocument(string $buyerOrderRefLineId): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerOrderRefLineId | string | :x: | <br/>An identifier for a position within an order placed by the buyer. Note: Reference is made to the order<br/>reference at the document level.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionQuotationReferencedDocument

#### Summary

_Set details of the related quotation position_

#### Signature

```php
public function setDocumentPositionQuotationReferencedDocument(
  ?string $quotationRefId = null,
  ?string $quotationRefLineId = null,
  ?DateTime $quotationRefDate = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionGrossPrice

#### Summary

_Set the unit price excluding sales tax before deduction of the discount on the item price._

#### Signature

```php
public function setDocumentPositionGrossPrice(
  float $chargeAmount,
  ?float $basisQuantity = null,
  ?string $basisQuantityUnitCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| chargeAmount | float | :x: | <br/>The unit price excluding sales tax before deduction of the discount on the item price.<br/>Note: If the price is shown according to the net calculation, the price must also be shown<br/>according to the gross calculation.
| basisQuantity | float | :heavy_check_mark: | <br/>The number of item units for which the price applies (price base quantity)
| basisQuantityUnitCode | string | :heavy_check_mark: | <br/>The unit code of the number of item units for which the price applies (price base quantity)

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Add detailed information on surcharges and discounts_

#### Signature

```php
public function addDocumentPositionGrossPriceAllowanceCharge(
  float $actualAmount,
  bool $isCharge,
  ?float $calculationPercent = null,
  ?float $basisAmount = null,
  ?string $reason = null,
  ?string $taxTypeCode = null,
  ?string $taxCategoryCode = null,
  ?float $rateApplicablePercent = null,
  ?float $sequence = null,
  ?float $basisQuantity = null,
  ?string $basisQuantityUnitCode = null,
  ?string $reasonCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | <br/>Discount on the item price. The total discount subtracted from the gross price to calculate the<br/>net price. Note: Only applies if the discount is given per unit and is not included in the gross price.
| isCharge | bool | :x: | <br/>Switch for surcharge/discount, if true then its an charge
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionGrossPriceAllowanceChargeSimple

#### Summary

_Detailed information on surcharges and discounts on item gross price_

#### Signature

```php
public function addDocumentPositionGrossPriceAllowanceChargeSimple(
  float $actualAmount,
  bool $isCharge,
  ?string $reason = null,
  ?string $reasonCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | <br/>Discount on the item price. The total discount subtracted from the gross price to calculate the<br/>net price. Note: Only applies if the discount is given per unit and is not included in the gross price.
| isCharge | bool | :x: | <br/>Switch for surcharge/discount, if true then its an charge
| reason | string | :heavy_check_mark: | <br/>The reason for the order line item trade price charge expressed as text.
| reasonCode | string | :heavy_check_mark: | <br/>The reason for the order line item trade price charge, expressed as a code.<br/>Use entries of the UNTDID 5189 and UNTDID 7161 code list . The order line level item trade price discount reason code<br/>and the order line level item trade price discount reason shall indicate the same item trade price<br/>charge reason. Example AEW for WEEE.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionNetPrice

#### Summary

_Set detailed information on the net price of the item_

#### Signature

```php
public function setDocumentPositionNetPrice(
  float $chargeAmount,
  ?float $basisQuantity = null,
  ?string $basisQuantityUnitCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| chargeAmount | float | :x: | <br/>The price of an item, exclusive of VAT, after subtracting item price discount.<br/>The Item net price has to be equal with the Item gross price less the Item price discount.
| basisQuantity | float | :heavy_check_mark: | <br/>The number of item units to which the price applies.
| basisQuantityUnitCode | string | :heavy_check_mark: | <br/>The unit of measure that applies to the Item price base quantity.<br/>The Item price base quantity unit of measure shall be the same as the requested quantity unit of measure.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionNetPriceTax

#### Summary

_Set the tax included in this trade price (for instance in case of  other Tax, or B2C Order with VAT)_

#### Signature

```php
public function setDocumentPositionNetPriceTax(
  string $categoryCode,
  string $typeCode,
  ?float $rateApplicablePercent = null,
  ?float $calculatedAmount = null,
  ?string $exemptionReason = null,
  ?string $exemptionReasonCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: | <br/>Coded description of a sales tax category<br/>The code specifying the category to which this trade related tax, levy or duty applies, such as codes<br/>for "Exempt from Tax", "Standard Rate", "Free Export Item - Tax Not Charged". Reference United Nations Code List (UNCL) 5305.<br/>The following entries of UNTDID 5305  are used (further clarification between brackets):<br/> - Standard rate (Liable for  TAX in a standard way)<br/> - Zero rated goods (Liable for TAX with a percentage rate of zero)<br/> - Exempt from tax<br/> - VAT Reverse Charge (Reverse charge VAT/IGIC/IPSI rules apply)<br/> - VAT exempt for intra community supply of goods (VAT/IGIC/IPSI not levied due to Intra-community supply rules)<br/> - Free export item, tax not charged<br/> - Services outside scope of tax (Sale is not subject to TAX)<br/> - Canary Islands General Indirect Tax (Liable for IGIC tax)<br/> - Liable for IPSI (Ceuta/Melilla tax)
| typeCode | string | :x: | <br/>The code specifying the type of trade related tax, levy or duty, such as a code for a Value Added Tax (VAT).<br/>Reference United Nations Code List (UNCL) 5153<br/>Value = VAT for VAT, ENV for Environmental, EXC for excise duty
| rateApplicablePercent | float | :heavy_check_mark: | <br/>The VAT rate, represented as percentage that applies to the ordered item.
| calculatedAmount | float | :heavy_check_mark: | <br/>A monetary value resulting from the calculation of this trade related tax, levy or duty.
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionNetPriceTax

#### Summary

_Add a tax included in this trade price (for instance in case of  other Tax, or B2C Order with VAT)_

#### Signature

```php
public function addDocumentPositionNetPriceTax(
  string $categoryCode,
  string $typeCode,
  ?float $rateApplicablePercent = null,
  ?float $calculatedAmount = null,
  ?string $exemptionReason = null,
  ?string $exemptionReasonCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: | <br/>Coded description of a sales tax category<br/>The code specifying the category to which this trade related tax, levy or duty applies, such as codes<br/>for "Exempt from Tax", "Standard Rate", "Free Export Item - Tax Not Charged". Reference United Nations Code List (UNCL) 5305.<br/>The following entries of UNTDID 5305  are used (further clarification between brackets):<br/> - Standard rate (Liable for  TAX in a standard way)<br/> - Zero rated goods (Liable for TAX with a percentage rate of zero)<br/> - Exempt from tax<br/> - VAT Reverse Charge (Reverse charge VAT/IGIC/IPSI rules apply)<br/> - VAT exempt for intra community supply of goods (VAT/IGIC/IPSI not levied due to Intra-community supply rules)<br/> - Free export item, tax not charged<br/> - Services outside scope of tax (Sale is not subject to TAX)<br/> - Canary Islands General Indirect Tax (Liable for IGIC tax)<br/> - Liable for IPSI (Ceuta/Melilla tax)
| typeCode | string | :x: | <br/>The code specifying the type of trade related tax, levy or duty, such as a code for a Value Added Tax (VAT).<br/>Reference United Nations Code List (UNCL) 5153<br/>Value = VAT for VAT, ENV for Environmental, EXC for excise duty
| rateApplicablePercent | float | :heavy_check_mark: | <br/>The VAT rate, represented as percentage that applies to the ordered item.
| calculatedAmount | float | :heavy_check_mark: | <br/>A monetary value resulting from the calculation of this trade related tax, levy or duty.
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionCatalogueReferencedDocument

#### Summary

_Set the Referenced Catalog ID applied to this line_

#### Signature

```php
public function setDocumentPositionCatalogueReferencedDocument(
  ?string $catalogueRefId = null,
  ?string $catalogueRefLineId = null,
  ?DateTime $catalogueRefDate = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionCatalogueReferencedDocument

#### Summary

_Add a Referenced Catalog ID applied to this line_

#### Signature

```php
public function addDocumentPositionCatalogueReferencedDocument(
  ?string $catalogueRefId = null,
  ?string $catalogueRefLineId = null,
  ?DateTime $catalogueRefDate = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionBlanketOrderReferencedDocument

#### Summary

_Set details of a blanket order referenced document on position-level_

#### Signature

```php
public function setDocumentPositionBlanketOrderReferencedDocument(
  string $blanketOrderRefLineId,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| blanketOrderRefLineId | string | :x: | <br/>The unique identifier of a line in the Blanket Order referenced document

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionUltimateCustomerOrderReferencedDocument

#### Summary

_Set the ultimate customer order referenced document (on line level)_

#### Signature

```php
public function setDocumentPositionUltimateCustomerOrderReferencedDocument(
  ?string $ultimateCustomerOrderRefId = null,
  ?string $ultimateCustomerOrderRefLineId = null,
  ?DateTime $ultimateCustomerOrderRefDate = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionUltimateCustomerOrderReferencedDocument

#### Summary

_Add an additional ultimate customer order referenced document (on line level)_

#### Signature

```php
public function addDocumentPositionUltimateCustomerOrderReferencedDocument(
  ?string $ultimateCustomerOrderRefId = null,
  ?string $ultimateCustomerOrderRefLineId = null,
  ?DateTime $ultimateCustomerOrderRefDate = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionPartialDelivery

#### Summary

_The indication, at line level, of whether or not this trade delivery can be partially delivered._

#### Signature

```php
public function setDocumentPositionPartialDelivery(bool $partialDelivery = false): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| partialDelivery | bool | :x: | <br/>If TRUE partial delivery is allowed

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionDeliverReqQuantity

#### Summary

_Set the quantity, at line level, requested for this trade delivery._

#### Signature

```php
public function setDocumentPositionDeliverReqQuantity(
  float $requestedQuantity,
  string $requestedQuantityUnitCode,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| requestedQuantity | float | :x: | <br/>The quantity, at line level, requested for this trade delivery.
| requestedQuantityUnitCode | string | :x: | <br/>Unit Code for the requested quantity.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionDeliverPackageQuantity

#### Summary

_Set the number of packages, at line level, in this trade delivery._

#### Signature

```php
public function setDocumentPositionDeliverPackageQuantity(
  float $packageQuantity,
  string $packageQuantityUnitCode,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| packageQuantity | float | :x: | <br/>The number of packages, at line level, in this trade delivery.
| packageQuantityUnitCode | string | :x: | <br/>Unit Code for the package quantity.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionDeliverPerPackageQuantity

#### Summary

_Set the number of packages, at line level, in this trade delivery._

#### Signature

```php
public function setDocumentPositionDeliverPerPackageQuantity(
  float $perPackageQuantity,
  string $perPackageQuantityUnitCode,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| perPackageQuantity | float | :x: | <br/>The number of packages, at line level, in this trade delivery.
| perPackageQuantityUnitCode | string | :x: | <br/>Unit Code for the package quantity.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionDeliverAgreedQuantity

#### Summary

_Set the quantity, at line level, agreed for this trade delivery._

#### Signature

```php
public function setDocumentPositionDeliverAgreedQuantity(
  float $agreedQuantity,
  string $agreedQuantityUnitCode,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| agreedQuantity | float | :x: | <br/>The quantity, at line level, agreed for this trade delivery.
| agreedQuantityUnitCode | string | :x: | <br/>Unit Code for the package quantity.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionRequestedDeliverySupplyChainEvent

#### Summary

_Get the requested date or period on which delivery is requested (on position level)_

#### Signature

```php
public function setDocumentPositionRequestedDeliverySupplyChainEvent(
  ?DateTime $occurrenceDateTime = null,
  ?DateTime $startDateTime = null,
  ?DateTime $endDateTime = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionRequestedDeliverySupplyChainEvent

#### Summary

_Add an requested date or period on which delivery is requested (on position level)_

#### Signature

```php
public function addDocumentPositionRequestedDeliverySupplyChainEvent(
  ?DateTime $occurrenceDateTime = null,
  ?DateTime $startDateTime = null,
  ?DateTime $endDateTime = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| occurrenceDateTime | DateTime | :heavy_check_mark: |
| startDateTime | DateTime | :heavy_check_mark: |
| endDateTime | DateTime | :heavy_check_mark: |

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionRequestedDespatchSupplyChainEvent

#### Summary

_Set the requested date or period on which pick up is requested (on position level)_

#### Signature

```php
public function setDocumentPositionRequestedDespatchSupplyChainEvent(
  ?DateTime $occurrenceDateTime = null,
  ?DateTime $startDateTime = null,
  ?DateTime $endDateTime = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionRequestedDespatchSupplyChainEvent

#### Summary

_Add an additional requested date or period on which pick up is requested (on position level)_

#### Signature

```php
public function addDocumentPositionRequestedDespatchSupplyChainEvent(
  ?DateTime $occurrenceDateTime = null,
  ?DateTime $startDateTime = null,
  ?DateTime $endDateTime = null,
): \OrderDocumentBuilder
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

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionTax

#### Summary

_Set the group of business terms providing information about the VAT applicable for the goods and<br/>services ordered on the order line._

#### Signature

```php
public function setDocumentPositionTax(
  string $categoryCode,
  string $typeCode,
  float $rateApplicablePercent,
  ?float $calculatedAmount = null,
  ?string $exemptionReason = null,
  ?string $exemptionReasonCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: | <br/>Coded description of a sales tax category<br/>The code specifying the category to which this trade related tax, levy or duty applies, such as codes<br/>for "Exempt from Tax", "Standard Rate", "Free Export Item - Tax Not Charged". Reference United Nations Code List (UNCL) 5305.<br/>The following entries of UNTDID 5305  are used (further clarification between brackets):<br/> - Standard rate (Liable for  TAX in a standard way)<br/> - Zero rated goods (Liable for TAX with a percentage rate of zero)<br/> - Exempt from tax<br/> - VAT Reverse Charge (Reverse charge VAT/IGIC/IPSI rules apply)<br/> - VAT exempt for intra community supply of goods (VAT/IGIC/IPSI not levied due to Intra-community supply rules)<br/> - Free export item, tax not charged<br/> - Services outside scope of tax (Sale is not subject to TAX)<br/> - Canary Islands General Indirect Tax (Liable for IGIC tax)<br/> - Liable for IPSI (Ceuta/Melilla tax)
| typeCode | string | :x: | <br/>The code specifying the type of trade related tax, levy or duty, such as a code for a Value Added Tax (VAT).<br/>Reference United Nations Code List (UNCL) 5153<br/>Value = VAT for VAT, ENV for Environmental, EXC for excise duty
| rateApplicablePercent | float | :x: | <br/>The VAT rate, represented as percentage that applies to the ordered item.
| calculatedAmount | float | :heavy_check_mark: | <br/>A monetary value resulting from the calculation of this trade related tax, levy or duty.
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionTax

#### Summary

_Add a group of business terms providing information about the VAT applicable for the goods and<br/>services ordered on the order line._

#### Signature

```php
public function addDocumentPositionTax(
  string $categoryCode,
  string $typeCode,
  float $rateApplicablePercent,
  ?float $calculatedAmount = null,
  ?string $exemptionReason = null,
  ?string $exemptionReasonCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: | <br/>Coded description of a sales tax category<br/>The code specifying the category to which this trade related tax, levy or duty applies, such as codes<br/>for "Exempt from Tax", "Standard Rate", "Free Export Item - Tax Not Charged". Reference United Nations Code List (UNCL) 5305.<br/>The following entries of UNTDID 5305  are used (further clarification between brackets):<br/> - Standard rate (Liable for  TAX in a standard way)<br/> - Zero rated goods (Liable for TAX with a percentage rate of zero)<br/> - Exempt from tax<br/> - VAT Reverse Charge (Reverse charge VAT/IGIC/IPSI rules apply)<br/> - VAT exempt for intra community supply of goods (VAT/IGIC/IPSI not levied due to Intra-community supply rules)<br/> - Free export item, tax not charged<br/> - Services outside scope of tax (Sale is not subject to TAX)<br/> - Canary Islands General Indirect Tax (Liable for IGIC tax)<br/> - Liable for IPSI (Ceuta/Melilla tax)
| typeCode | string | :x: | <br/>The code specifying the type of trade related tax, levy or duty, such as a code for a Value Added Tax (VAT).<br/>Reference United Nations Code List (UNCL) 5153<br/>Value = VAT for VAT, ENV for Environmental, EXC for excise duty
| rateApplicablePercent | float | :x: | <br/>The VAT rate, represented as percentage that applies to the ordered item.
| calculatedAmount | float | :heavy_check_mark: | <br/>A monetary value resulting from the calculation of this trade related tax, levy or duty.
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionAllowanceCharge

#### Summary

_Add surcharges and discounts on position level_

#### Signature

```php
public function setDocumentPositionAllowanceCharge(
  float $actualAmount,
  bool $isCharge,
  ?float $calculationPercent = null,
  ?float $basisAmount = null,
  ?string $reasonCode = null,
  ?string $reason = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | <br/>The amount of an allowance, without VAT.
| isCharge | bool | :x: | <br/>Indicator indicating whether the following data is for a charge or an allowance.
| calculationPercent | float | :heavy_check_mark: | <br/>The percentage that may be used, in conjunction with the order line allowance base amount,<br/>to calculate the order line allowance amount.
| basisAmount | float | :heavy_check_mark: | <br/>The base amount that may be used, in conjunction with the order line allowance percentage,<br/>to calculate the order line allowance amount.
| reasonCode | string | :heavy_check_mark: | <br/>The reason for the order line allowance, expressed as a code.<br/>Use entries of the UNTDID 5189 code list. The order line level allowance reason code and the order<br/>line level allowance reason shall indicate the same allowance reason.
| reason | string | :heavy_check_mark: | <br/>The reason for the order line allowance, expressed as text.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### addDocumentPositionAllowanceCharge

#### Summary

_Add surcharges and discounts on position level_

#### Signature

```php
public function addDocumentPositionAllowanceCharge(
  float $actualAmount,
  bool $isCharge,
  ?float $calculationPercent = null,
  ?float $basisAmount = null,
  ?string $reasonCode = null,
  ?string $reason = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | <br/>The amount of an allowance, without VAT.
| isCharge | bool | :x: | <br/>Indicator indicating whether the following data is for a charge or an allowance.
| calculationPercent | float | :heavy_check_mark: | <br/>The percentage that may be used, in conjunction with the order line allowance base amount,<br/>to calculate the order line allowance amount.
| basisAmount | float | :heavy_check_mark: | <br/>The base amount that may be used, in conjunction with the order line allowance percentage,<br/>to calculate the order line allowance amount.
| reasonCode | string | :heavy_check_mark: | <br/>The reason for the order line allowance, expressed as a code.<br/>Use entries of the UNTDID 5189 code list. The order line level allowance reason code and the order<br/>line level allowance reason shall indicate the same allowance reason.
| reason | string | :heavy_check_mark: | <br/>The reason for the order line allowance, expressed as text.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionLineSummation

#### Summary

_Set information on position totals_

#### Signature

```php
public function setDocumentPositionLineSummation(
  float $lineTotalAmount,
  ?float $totalAllowanceChargeAmount = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineTotalAmount | float | :x: | <br/>The total amount of the order line.<br/>The amount is “net” without VAT, i.e. inclusive of line level allowances and charges as well as other relevant taxes.
| totalAllowanceChargeAmount | float | :heavy_check_mark: | <br/>A monetary value of a total allowance and charge reported in this trade settlement line monetary summation.<br/>The amount is “net” without VAT, i.e. inclusive of line level allowances and charges as well as other relevant taxes.

#### Returns

Returns a value of type __\OrderDocumentBuilder__

### setDocumentPositionReceivableTradeAccountingAccount

#### Summary

_Set an AccountingAccount on position level_

#### Signature

```php
public function setDocumentPositionReceivableTradeAccountingAccount(
  string $id,
  ?string $typeCode = null,
): \OrderDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | <br/>The unique identifier for this trade accounting account.
| typeCode | string | :heavy_check_mark: | <br/>The code specifying the type of trade accounting account, such as<br/>general (main), secondary, cost accounting or budget account.

#### Returns

Returns a value of type __\OrderDocumentBuilder__
