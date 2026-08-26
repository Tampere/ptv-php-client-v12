# OpenAPIClient-php

# Description

This is the beta version of the v12 api. **For more information see the [suomi.fi service developer's documentation](https://kehittajille.suomi.fi/palvelut/palvelutietovaranto/rajapinta-ja-arkkitehtuuriuudistus)**

## Authentication

API key is required to use the API. On how to create and API key see the [API key user guide](https://kehittajille.suomi.fi/palvelut/palvelutietovaranto/rajapinta-ja-arkkitehtuuriuudistus/api-avaimen-kayttoohje-ptv-rajapintaversio-12)

## Code Generation

When generating code from the api specification make sure the code generator supports [OpenAPI Specification v3.1.1](https://spec.openapis.org/oas/v3.1.1.html). Some code generators only support older versions which typically means they do not know how to process `ref`, `anyOf` or `oneOf` correctly causing code generation to generate same type/class multiple times.

The [OpenAPI Generator](https://openapi-generator.tech/) ([GitHub](https://github.com/OpenAPITools/openapi-generator)) has beta support for OAS v3.1.



## Installation & Usage

### Requirements

PHP 8.1 and later.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/Tampere/ptv-php-client-v12.git"

    }
  ],
  "require": {
    "tampere/ptv-client-v12": "^1.0"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/OpenAPIClient-php/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');




$apiInstance = new OpenAPI\Client\Api\ConnectionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$service_content_id = 'service_content_id_example'; // string
$channel_content_id = 'channel_content_id_example'; // string

try {
    $result = $apiInstance->getConnection($service_content_id, $channel_content_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectionApi->getConnection: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *https://api-gw.palvelutietovaranto.trn.suomi.fi*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*ConnectionApi* | [**getConnection**](docs/Api/ConnectionApi.md#getconnection) | **GET** /api/v12/connection/{serviceContentId}/{channelContentId} | By service and channel content id:s
*ConnectionApi* | [**searchConnections**](docs/Api/ConnectionApi.md#searchconnections) | **GET** /api/v12/connection/search | Search Connections
*CountriesApi* | [**getCountryCodes**](docs/Api/CountriesApi.md#getcountrycodes) | **GET** /api/v12/country-codes | Paginated list
*GeneralDescriptionApi* | [**archivedGeneralDescriptions**](docs/Api/GeneralDescriptionApi.md#archivedgeneraldescriptions) | **GET** /api/v12/general-description/archived | Get archived general descriptions
*GeneralDescriptionApi* | [**getGeneralDescription**](docs/Api/GeneralDescriptionApi.md#getgeneraldescription) | **GET** /api/v12/general-description/{contentId} | By content id
*GeneralDescriptionApi* | [**searchGeneralDescriptions**](docs/Api/GeneralDescriptionApi.md#searchgeneraldescriptions) | **GET** /api/v12/general-description/search | Search general descriptions
*HealthCheckApi* | [**getLiveness**](docs/Api/HealthCheckApi.md#getliveness) | **GET** /health/liveness | Liveness
*HealthCheckApi* | [**getReadiness**](docs/Api/HealthCheckApi.md#getreadiness) | **GET** /health/readiness | Readiness
*IndustrialClassesApi* | [**getIndustrialClasses**](docs/Api/IndustrialClassesApi.md#getindustrialclasses) | **GET** /api/v12/industrial-classes | Paginated list
*LanguagesApi* | [**getLanguageCodes**](docs/Api/LanguagesApi.md#getlanguagecodes) | **GET** /api/v12/language-codes | Paginated list
*LifeEventsApi* | [**getLifeEvents**](docs/Api/LifeEventsApi.md#getlifeevents) | **GET** /api/v12/life-events | Paginated list
*MunicipalitiesApi* | [**getMunicipalityCodes**](docs/Api/MunicipalitiesApi.md#getmunicipalitycodes) | **GET** /api/v12/municipality-codes | Paginated list
*OntologyTermsApi* | [**getOntologyTerms**](docs/Api/OntologyTermsApi.md#getontologyterms) | **GET** /api/v12/ontology-terms | Paginated list
*OrganizationApi* | [**archivedOrganizations**](docs/Api/OrganizationApi.md#archivedorganizations) | **GET** /api/v12/organization/archived | Get archived organizations
*OrganizationApi* | [**getOrganization**](docs/Api/OrganizationApi.md#getorganization) | **GET** /api/v12/organization/{contentId} | By content id
*OrganizationApi* | [**organizationHierarchy**](docs/Api/OrganizationApi.md#organizationhierarchy) | **GET** /api/v12/organization/hierarchy/{contentId} | Get organization hierarchy tree
*OrganizationApi* | [**searchOrganizations**](docs/Api/OrganizationApi.md#searchorganizations) | **GET** /api/v12/organization/search | Search organizations
*PostalCodesApi* | [**getPostalCodes**](docs/Api/PostalCodesApi.md#getpostalcodes) | **GET** /api/v12/postal-codes | Paginated list
*RegionsApi* | [**getRegionCodes**](docs/Api/RegionsApi.md#getregioncodes) | **GET** /api/v12/region-codes | Paginated list
*ServiceApi* | [**archivedServices**](docs/Api/ServiceApi.md#archivedservices) | **GET** /api/v12/service/archived | Get archived services
*ServiceApi* | [**getService**](docs/Api/ServiceApi.md#getservice) | **GET** /api/v12/service/{contentId} | By content id
*ServiceApi* | [**searchServices**](docs/Api/ServiceApi.md#searchservices) | **GET** /api/v12/service/search | Search services
*ServiceChannelApi* | [**archivedChannels**](docs/Api/ServiceChannelApi.md#archivedchannels) | **GET** /api/v12/service-channel/archived | Get archived service channels
*ServiceChannelApi* | [**getChannel**](docs/Api/ServiceChannelApi.md#getchannel) | **GET** /api/v12/service-channel/{contentId} | Service channel by content id
*ServiceChannelApi* | [**searchChannels**](docs/Api/ServiceChannelApi.md#searchchannels) | **GET** /api/v12/service-channel/search | Search service channels
*ServiceClassesApi* | [**getServiceClasses**](docs/Api/ServiceClassesApi.md#getserviceclasses) | **GET** /api/v12/service-classes | Paginated list
*ServiceCollectionApi* | [**archivedServiceCollections**](docs/Api/ServiceCollectionApi.md#archivedservicecollections) | **GET** /api/v12/service-collection/archived | Get archived service collections
*ServiceCollectionApi* | [**getServiceCollection**](docs/Api/ServiceCollectionApi.md#getservicecollection) | **GET** /api/v12/service-collection/{contentId} | By content id
*ServiceCollectionApi* | [**searchServiceCollections**](docs/Api/ServiceCollectionApi.md#searchservicecollections) | **GET** /api/v12/service-collection/search | Search service collections
*TargetGroupsApi* | [**getTargetGroups**](docs/Api/TargetGroupsApi.md#gettargetgroups) | **GET** /api/v12/target-groups | Paginated list
*WellbeingServicesCountiesApi* | [**getWellbeingServicesCounties**](docs/Api/WellbeingServicesCountiesApi.md#getwellbeingservicescounties) | **GET** /api/v12/wellbeing-services-county-codes | Paginated list

## Models

- [AccessibilityClassificationLevel](docs/Model/AccessibilityClassificationLevel.md)
- [AllowedConnectionType](docs/Model/AllowedConnectionType.md)
- [ArchivedEntitiesRequest](docs/Model/ArchivedEntitiesRequest.md)
- [ArchivedEntitiesResponse](docs/Model/ArchivedEntitiesResponse.md)
- [ArchivedEntityResponse](docs/Model/ArchivedEntityResponse.md)
- [AreaCodeQueryString](docs/Model/AreaCodeQueryString.md)
- [AreaLimitedAreaRequest](docs/Model/AreaLimitedAreaRequest.md)
- [AreaSearchParams](docs/Model/AreaSearchParams.md)
- [AreaTypesRequest](docs/Model/AreaTypesRequest.md)
- [AreaTypesResponse](docs/Model/AreaTypesResponse.md)
- [BaseChannelLanguageVersionRequest](docs/Model/BaseChannelLanguageVersionRequest.md)
- [BaseChannelRequest](docs/Model/BaseChannelRequest.md)
- [BaseChannelResponse](docs/Model/BaseChannelResponse.md)
- [BaseGeneralDescriptionLanguageVersionResponse](docs/Model/BaseGeneralDescriptionLanguageVersionResponse.md)
- [BaseGeneralDescriptionResponse](docs/Model/BaseGeneralDescriptionResponse.md)
- [BaseOrganizationResponse](docs/Model/BaseOrganizationResponse.md)
- [BaseOrganizationResponseContactAddresses](docs/Model/BaseOrganizationResponseContactAddresses.md)
- [BaseOrganizationResponseLocation](docs/Model/BaseOrganizationResponseLocation.md)
- [BaseServiceLanguageVersionResponse](docs/Model/BaseServiceLanguageVersionResponse.md)
- [BaseServiceRequest](docs/Model/BaseServiceRequest.md)
- [BaseServiceResponse](docs/Model/BaseServiceResponse.md)
- [ChannelResponse](docs/Model/ChannelResponse.md)
- [ChannelSearchResponse](docs/Model/ChannelSearchResponse.md)
- [ChannelType](docs/Model/ChannelType.md)
- [CodeListQueryString](docs/Model/CodeListQueryString.md)
- [CompanyOrganizationResponse](docs/Model/CompanyOrganizationResponse.md)
- [ConnectionChargeType](docs/Model/ConnectionChargeType.md)
- [ConnectionContactAddresses](docs/Model/ConnectionContactAddresses.md)
- [ConnectionLanguageVersionResponse](docs/Model/ConnectionLanguageVersionResponse.md)
- [ConnectionLanguageVersionsResponse](docs/Model/ConnectionLanguageVersionsResponse.md)
- [ConnectionRequest](docs/Model/ConnectionRequest.md)
- [ConnectionResponse](docs/Model/ConnectionResponse.md)
- [ConnectionSearchRequest](docs/Model/ConnectionSearchRequest.md)
- [ConnectionSearchResponse](docs/Model/ConnectionSearchResponse.md)
- [ContinuousAlwaysValidServiceHour](docs/Model/ContinuousAlwaysValidServiceHour.md)
- [ContinuousDateRangeServiceHour](docs/Model/ContinuousDateRangeServiceHour.md)
- [ContinuousWeekdaysUntilFurtherNoticeServiceHour](docs/Model/ContinuousWeekdaysUntilFurtherNoticeServiceHour.md)
- [CoordinateResponse](docs/Model/CoordinateResponse.md)
- [CountryCode](docs/Model/CountryCode.md)
- [CountryCodeResponse](docs/Model/CountryCodeResponse.md)
- [CountryCodesQueryString](docs/Model/CountryCodesQueryString.md)
- [DeliveryAddress](docs/Model/DeliveryAddress.md)
- [DeliveryInformationDeliveryAddress](docs/Model/DeliveryInformationDeliveryAddress.md)
- [DomesticPhoneNumberRequest](docs/Model/DomesticPhoneNumberRequest.md)
- [DomesticPhoneNumberResponse](docs/Model/DomesticPhoneNumberResponse.md)
- [EInvoiceAddressResponse](docs/Model/EInvoiceAddressResponse.md)
- [EServiceChannelLanguageVersionRequest](docs/Model/EServiceChannelLanguageVersionRequest.md)
- [EServiceChannelLanguageVersionResponse](docs/Model/EServiceChannelLanguageVersionResponse.md)
- [EServiceChannelLanguageVersionsRequest](docs/Model/EServiceChannelLanguageVersionsRequest.md)
- [EServiceChannelLanguageVersionsResponse](docs/Model/EServiceChannelLanguageVersionsResponse.md)
- [EServiceChannelResponse](docs/Model/EServiceChannelResponse.md)
- [EServiceChannelType](docs/Model/EServiceChannelType.md)
- [ElectronicIdentification](docs/Model/ElectronicIdentification.md)
- [EmailRequest](docs/Model/EmailRequest.md)
- [EmailResponse](docs/Model/EmailResponse.md)
- [ExceptionalDateRangeServiceHour](docs/Model/ExceptionalDateRangeServiceHour.md)
- [ExceptionalServiceHourOpeningStatusType](docs/Model/ExceptionalServiceHourOpeningStatusType.md)
- [ExceptionalWeekdayHourType](docs/Model/ExceptionalWeekdayHourType.md)
- [ExtendedGeneralDescriptionLanguageVersionResponse](docs/Model/ExtendedGeneralDescriptionLanguageVersionResponse.md)
- [ExternalId](docs/Model/ExternalId.md)
- [FaxNumberRequest](docs/Model/FaxNumberRequest.md)
- [FaxNumberResponse](docs/Model/FaxNumberResponse.md)
- [ForeignAddressResponse](docs/Model/ForeignAddressResponse.md)
- [GeneralDescriptionPermitOrOtherObligationLanguageVersionsResponse](docs/Model/GeneralDescriptionPermitOrOtherObligationLanguageVersionsResponse.md)
- [GeneralDescriptionPermitOrOtherObligationResponse](docs/Model/GeneralDescriptionPermitOrOtherObligationResponse.md)
- [GeneralDescriptionProfessionalQualificationResponse](docs/Model/GeneralDescriptionProfessionalQualificationResponse.md)
- [GeneralDescriptionProfessionalQualificationsLanguageVersionResponse](docs/Model/GeneralDescriptionProfessionalQualificationsLanguageVersionResponse.md)
- [GeneralDescriptionResponse](docs/Model/GeneralDescriptionResponse.md)
- [GeneralDescriptionServiceLanguageVersionsResponse](docs/Model/GeneralDescriptionServiceLanguageVersionsResponse.md)
- [GeneralDescriptionServiceResponse](docs/Model/GeneralDescriptionServiceResponse.md)
- [GeneralDescriptionType](docs/Model/GeneralDescriptionType.md)
- [Holiday](docs/Model/Holiday.md)
- [HolidayHourType](docs/Model/HolidayHourType.md)
- [HolidayServiceHourType](docs/Model/HolidayServiceHourType.md)
- [IndustrialClass](docs/Model/IndustrialClass.md)
- [IndustrialClassesResponse](docs/Model/IndustrialClassesResponse.md)
- [InternationalPhoneNumberRequest](docs/Model/InternationalPhoneNumberRequest.md)
- [InternationalPhoneNumberResponse](docs/Model/InternationalPhoneNumberResponse.md)
- [LanguageCode](docs/Model/LanguageCode.md)
- [LanguageCodeResponse](docs/Model/LanguageCodeResponse.md)
- [LanguageCodesQueryString](docs/Model/LanguageCodesQueryString.md)
- [LegislationLinkRequest](docs/Model/LegislationLinkRequest.md)
- [LegislationLinkResponse](docs/Model/LegislationLinkResponse.md)
- [LifeEvent](docs/Model/LifeEvent.md)
- [LifeEventsResponse](docs/Model/LifeEventsResponse.md)
- [LimitedArea](docs/Model/LimitedArea.md)
- [LimitedArea1](docs/Model/LimitedArea1.md)
- [LocalizedOrganizationLanguageVersionsRequest](docs/Model/LocalizedOrganizationLanguageVersionsRequest.md)
- [LocalizedOrganizationLanguageVersionsResponse](docs/Model/LocalizedOrganizationLanguageVersionsResponse.md)
- [MatchType](docs/Model/MatchType.md)
- [MigratedContentResponse](docs/Model/MigratedContentResponse.md)
- [MunicipalityCode](docs/Model/MunicipalityCode.md)
- [MunicipalityCodeResponse](docs/Model/MunicipalityCodeResponse.md)
- [MunicipalityOrganizationArea](docs/Model/MunicipalityOrganizationArea.md)
- [MunicipalityOrganizationResponse](docs/Model/MunicipalityOrganizationResponse.md)
- [NonProfitOrganizationResponse](docs/Model/NonProfitOrganizationResponse.md)
- [NormalServiceHoursType](docs/Model/NormalServiceHoursType.md)
- [NotFoundStatusType](docs/Model/NotFoundStatusType.md)
- [NotUsed](docs/Model/NotUsed.md)
- [OntologyTerm](docs/Model/OntologyTerm.md)
- [OntologyTermQueryString](docs/Model/OntologyTermQueryString.md)
- [OntologyTermsResponse](docs/Model/OntologyTermsResponse.md)
- [OpeningStatusType](docs/Model/OpeningStatusType.md)
- [OrganizationEmailAddressResponse](docs/Model/OrganizationEmailAddressResponse.md)
- [OrganizationFilterParams](docs/Model/OrganizationFilterParams.md)
- [OrganizationHierarchyResponse](docs/Model/OrganizationHierarchyResponse.md)
- [OrganizationHierarchyResponseEdgesInner](docs/Model/OrganizationHierarchyResponseEdgesInner.md)
- [OrganizationResponse](docs/Model/OrganizationResponse.md)
- [OrganizationResponseLanguageVersion](docs/Model/OrganizationResponseLanguageVersion.md)
- [OrganizationType](docs/Model/OrganizationType.md)
- [OtherAddressResponse](docs/Model/OtherAddressResponse.md)
- [OtherProducerRequest](docs/Model/OtherProducerRequest.md)
- [OtherProducerRequestName](docs/Model/OtherProducerRequestName.md)
- [OtherProducerResponse](docs/Model/OtherProducerResponse.md)
- [PaginatedType](docs/Model/PaginatedType.md)
- [PaginationParams](docs/Model/PaginationParams.md)
- [PartialExceptionalWeek](docs/Model/PartialExceptionalWeek.md)
- [PartialExceptionalWeekMonday](docs/Model/PartialExceptionalWeekMonday.md)
- [PartialWeek](docs/Model/PartialWeek.md)
- [PermitOrOtherObligationLanguageVersionsResponse](docs/Model/PermitOrOtherObligationLanguageVersionsResponse.md)
- [PermitOrOtherObligationServiceLanguageVersionRequest](docs/Model/PermitOrOtherObligationServiceLanguageVersionRequest.md)
- [PermitOrOtherObligationServiceLanguageVersionResponse](docs/Model/PermitOrOtherObligationServiceLanguageVersionResponse.md)
- [PermitOrOtherObligationServiceLanguageVersionsRequest](docs/Model/PermitOrOtherObligationServiceLanguageVersionsRequest.md)
- [PermitOrOtherObligationServiceLanguageVersionsRequest1](docs/Model/PermitOrOtherObligationServiceLanguageVersionsRequest1.md)
- [PermitOrOtherObligationServiceRequest](docs/Model/PermitOrOtherObligationServiceRequest.md)
- [PermitOrOtherObligationServiceRequestLanguageVersions](docs/Model/PermitOrOtherObligationServiceRequestLanguageVersions.md)
- [PermitOrOtherObligationServiceResponse](docs/Model/PermitOrOtherObligationServiceResponse.md)
- [PermitOrOtherObligationServiceWithExternalIdRequest](docs/Model/PermitOrOtherObligationServiceWithExternalIdRequest.md)
- [PhoneChannelLanguageVersionRequest](docs/Model/PhoneChannelLanguageVersionRequest.md)
- [PhoneChannelLanguageVersionResponse](docs/Model/PhoneChannelLanguageVersionResponse.md)
- [PhoneChannelLanguageVersionsRequest](docs/Model/PhoneChannelLanguageVersionsRequest.md)
- [PhoneChannelLanguageVersionsResponse](docs/Model/PhoneChannelLanguageVersionsResponse.md)
- [PhoneChannelResponse](docs/Model/PhoneChannelResponse.md)
- [PhoneChannelType](docs/Model/PhoneChannelType.md)
- [PhoneChargeType](docs/Model/PhoneChargeType.md)
- [PhoneNumberRequest](docs/Model/PhoneNumberRequest.md)
- [PhoneNumberResponse](docs/Model/PhoneNumberResponse.md)
- [PostEServiceChannelRequest](docs/Model/PostEServiceChannelRequest.md)
- [PostMainOrganizationExternalIdRequest](docs/Model/PostMainOrganizationExternalIdRequest.md)
- [PostMainOrganizationRequest](docs/Model/PostMainOrganizationRequest.md)
- [PostOfficeBoxAddressResponse](docs/Model/PostOfficeBoxAddressResponse.md)
- [PostOfficeBoxDeliveryAddress](docs/Model/PostOfficeBoxDeliveryAddress.md)
- [PostOfficeBoxDeliveryAddressRequest](docs/Model/PostOfficeBoxDeliveryAddressRequest.md)
- [PostOfficeBoxDeliveryAddressRequestAdditionalInformation](docs/Model/PostOfficeBoxDeliveryAddressRequestAdditionalInformation.md)
- [PostOfficeBoxDeliveryAddressRequestPostOfficeBox](docs/Model/PostOfficeBoxDeliveryAddressRequestPostOfficeBox.md)
- [PostOfficeBoxDeliveryAddressRequestRecipient](docs/Model/PostOfficeBoxDeliveryAddressRequestRecipient.md)
- [PostOrganizationLanguageVersion](docs/Model/PostOrganizationLanguageVersion.md)
- [PostOrganizationLanguageVersionContactEmailsInner](docs/Model/PostOrganizationLanguageVersionContactEmailsInner.md)
- [PostOrganizationLanguageVersionContactWebPagesInner](docs/Model/PostOrganizationLanguageVersionContactWebPagesInner.md)
- [PostPhoneChannelRequest](docs/Model/PostPhoneChannelRequest.md)
- [PostPrintableFormChannelRequest](docs/Model/PostPrintableFormChannelRequest.md)
- [PostServiceLocationChannelRequest](docs/Model/PostServiceLocationChannelRequest.md)
- [PostServiceRequest](docs/Model/PostServiceRequest.md)
- [PostSubOrganizationExternalIdRequest](docs/Model/PostSubOrganizationExternalIdRequest.md)
- [PostSubOrganizationExternalIdRequestEInvoiceAddressesInner](docs/Model/PostSubOrganizationExternalIdRequestEInvoiceAddressesInner.md)
- [PostSubOrganizationExternalIdRequestEInvoiceAddressesInnerAdditionalInformation](docs/Model/PostSubOrganizationExternalIdRequestEInvoiceAddressesInnerAdditionalInformation.md)
- [PostSubOrganizationRequest](docs/Model/PostSubOrganizationRequest.md)
- [PostSubOrganizationRequestEInvoiceAddressesInner](docs/Model/PostSubOrganizationRequestEInvoiceAddressesInner.md)
- [PostSubOrganizationRequestEInvoiceAddressesInnerAdditionalInformation](docs/Model/PostSubOrganizationRequestEInvoiceAddressesInnerAdditionalInformation.md)
- [PostWebPageChannelRequest](docs/Model/PostWebPageChannelRequest.md)
- [PostalCode](docs/Model/PostalCode.md)
- [PostalCodeResponse](docs/Model/PostalCodeResponse.md)
- [PrintableFormChannelLanguageVersionRequest](docs/Model/PrintableFormChannelLanguageVersionRequest.md)
- [PrintableFormChannelLanguageVersionRequestFormFilesInner](docs/Model/PrintableFormChannelLanguageVersionRequestFormFilesInner.md)
- [PrintableFormChannelLanguageVersionResponse](docs/Model/PrintableFormChannelLanguageVersionResponse.md)
- [PrintableFormChannelLanguageVersionResponseFormFilesInner](docs/Model/PrintableFormChannelLanguageVersionResponseFormFilesInner.md)
- [PrintableFormChannelLanguageVersionsRequest](docs/Model/PrintableFormChannelLanguageVersionsRequest.md)
- [PrintableFormChannelLanguageVersionsResponse](docs/Model/PrintableFormChannelLanguageVersionsResponse.md)
- [PrintableFormChannelResponse](docs/Model/PrintableFormChannelResponse.md)
- [PrintableFormChannelType](docs/Model/PrintableFormChannelType.md)
- [ProblemDetailsNotFoundType](docs/Model/ProblemDetailsNotFoundType.md)
- [ProblemDetailsType](docs/Model/ProblemDetailsType.md)
- [ProblemDetailsWithErrorsType](docs/Model/ProblemDetailsWithErrorsType.md)
- [ProducerRequest](docs/Model/ProducerRequest.md)
- [ProducerResponse](docs/Model/ProducerResponse.md)
- [ProducersRequest](docs/Model/ProducersRequest.md)
- [ProducersResponse](docs/Model/ProducersResponse.md)
- [ProfessionalQualificationServiceLanguageVersionRequest](docs/Model/ProfessionalQualificationServiceLanguageVersionRequest.md)
- [ProfessionalQualificationServiceLanguageVersionResponse](docs/Model/ProfessionalQualificationServiceLanguageVersionResponse.md)
- [ProfessionalQualificationServiceLanguageVersionsRequest](docs/Model/ProfessionalQualificationServiceLanguageVersionsRequest.md)
- [ProfessionalQualificationServiceLanguageVersionsRequest1](docs/Model/ProfessionalQualificationServiceLanguageVersionsRequest1.md)
- [ProfessionalQualificationServiceRequest](docs/Model/ProfessionalQualificationServiceRequest.md)
- [ProfessionalQualificationServiceRequestLanguageVersions](docs/Model/ProfessionalQualificationServiceRequestLanguageVersions.md)
- [ProfessionalQualificationServiceResponse](docs/Model/ProfessionalQualificationServiceResponse.md)
- [ProfessionalQualificationServiceWithExternalIdRequest](docs/Model/ProfessionalQualificationServiceWithExternalIdRequest.md)
- [ProfessionalQualificationsLanguageVersionResponse](docs/Model/ProfessionalQualificationsLanguageVersionResponse.md)
- [PublishingTimeFilterParams](docs/Model/PublishingTimeFilterParams.md)
- [PutMainOrganizationRequest](docs/Model/PutMainOrganizationRequest.md)
- [PutServiceRequest](docs/Model/PutServiceRequest.md)
- [PutSubOrganizationRequest](docs/Model/PutSubOrganizationRequest.md)
- [RegionCode](docs/Model/RegionCode.md)
- [RegionCodeResponse](docs/Model/RegionCodeResponse.md)
- [RegionalOrganizationResponse](docs/Model/RegionalOrganizationResponse.md)
- [RepetitionEveryYear](docs/Model/RepetitionEveryYear.md)
- [RepetitionInSelectedYears](docs/Model/RepetitionInSelectedYears.md)
- [RepetitionType](docs/Model/RepetitionType.md)
- [SearchChannelsRequest](docs/Model/SearchChannelsRequest.md)
- [SearchGeneralDescriptionsRequest](docs/Model/SearchGeneralDescriptionsRequest.md)
- [SearchGeneralDescriptionsResponse](docs/Model/SearchGeneralDescriptionsResponse.md)
- [SearchOrganizationsRequest](docs/Model/SearchOrganizationsRequest.md)
- [SearchOrganizationsResponse](docs/Model/SearchOrganizationsResponse.md)
- [SearchServicesRequest](docs/Model/SearchServicesRequest.md)
- [SelfProducer](docs/Model/SelfProducer.md)
- [ServiceChargeType](docs/Model/ServiceChargeType.md)
- [ServiceClass](docs/Model/ServiceClass.md)
- [ServiceClassesResponse](docs/Model/ServiceClassesResponse.md)
- [ServiceClassificationFilterParms](docs/Model/ServiceClassificationFilterParms.md)
- [ServiceCollectionFilterParams](docs/Model/ServiceCollectionFilterParams.md)
- [ServiceCollectionItemResponse](docs/Model/ServiceCollectionItemResponse.md)
- [ServiceCollectionLanguageVersionResponse](docs/Model/ServiceCollectionLanguageVersionResponse.md)
- [ServiceCollectionLanguageVersionsResponse](docs/Model/ServiceCollectionLanguageVersionsResponse.md)
- [ServiceCollectionListingResponse](docs/Model/ServiceCollectionListingResponse.md)
- [ServiceCollectionResponse](docs/Model/ServiceCollectionResponse.md)
- [ServiceCollectionSearchRequest](docs/Model/ServiceCollectionSearchRequest.md)
- [ServiceCollectionSearchResponse](docs/Model/ServiceCollectionSearchResponse.md)
- [ServiceExternalIdRequest](docs/Model/ServiceExternalIdRequest.md)
- [ServiceFundingType](docs/Model/ServiceFundingType.md)
- [ServiceHoursResponse](docs/Model/ServiceHoursResponse.md)
- [ServiceLanguage](docs/Model/ServiceLanguage.md)
- [ServiceLocationChannelContactAddresses](docs/Model/ServiceLocationChannelContactAddresses.md)
- [ServiceLocationChannelLanguageVersionRequest](docs/Model/ServiceLocationChannelLanguageVersionRequest.md)
- [ServiceLocationChannelLanguageVersionResponse](docs/Model/ServiceLocationChannelLanguageVersionResponse.md)
- [ServiceLocationChannelLanguageVersionsRequest](docs/Model/ServiceLocationChannelLanguageVersionsRequest.md)
- [ServiceLocationChannelLanguageVersionsResponse](docs/Model/ServiceLocationChannelLanguageVersionsResponse.md)
- [ServiceLocationChannelLocation](docs/Model/ServiceLocationChannelLocation.md)
- [ServiceLocationChannelResponse](docs/Model/ServiceLocationChannelResponse.md)
- [ServiceLocationChannelType](docs/Model/ServiceLocationChannelType.md)
- [ServiceResponse](docs/Model/ServiceResponse.md)
- [ServiceSearchResponse](docs/Model/ServiceSearchResponse.md)
- [ServiceServiceLanguageVersionRequest](docs/Model/ServiceServiceLanguageVersionRequest.md)
- [ServiceServiceLanguageVersionsRequest](docs/Model/ServiceServiceLanguageVersionsRequest.md)
- [ServiceServiceRequest](docs/Model/ServiceServiceRequest.md)
- [ServiceServiceWithExternalIdRequest](docs/Model/ServiceServiceWithExternalIdRequest.md)
- [ServiceType](docs/Model/ServiceType.md)
- [ServiceTypeServiceLanguageVersionsResponse](docs/Model/ServiceTypeServiceLanguageVersionsResponse.md)
- [ServiceTypeServiceResponse](docs/Model/ServiceTypeServiceResponse.md)
- [Signature](docs/Model/Signature.md)
- [SignatureNotRequired](docs/Model/SignatureNotRequired.md)
- [SignatureNotRequiredRequest](docs/Model/SignatureNotRequiredRequest.md)
- [SignatureRequest](docs/Model/SignatureRequest.md)
- [SignatureRequired](docs/Model/SignatureRequired.md)
- [SignatureRequiredRequest](docs/Model/SignatureRequiredRequest.md)
- [SmsNumberRequest](docs/Model/SmsNumberRequest.md)
- [SmsNumberResponse](docs/Model/SmsNumberResponse.md)
- [StateOrganizationResponse](docs/Model/StateOrganizationResponse.md)
- [StreetAddressDeliveryAddress](docs/Model/StreetAddressDeliveryAddress.md)
- [StreetAddressDeliveryAddressRecipient](docs/Model/StreetAddressDeliveryAddressRecipient.md)
- [StreetAddressResponse](docs/Model/StreetAddressResponse.md)
- [StreetAddressWithAccessibilityInformationResponse](docs/Model/StreetAddressWithAccessibilityInformationResponse.md)
- [TargetGroup](docs/Model/TargetGroup.md)
- [TargetGroupsResponse](docs/Model/TargetGroupsResponse.md)
- [TelephoneNumberRequest](docs/Model/TelephoneNumberRequest.md)
- [TelephoneNumberResponse](docs/Model/TelephoneNumberResponse.md)
- [ValidationErrorType](docs/Model/ValidationErrorType.md)
- [VoucherTypesRequest](docs/Model/VoucherTypesRequest.md)
- [VoucherTypesResponse](docs/Model/VoucherTypesResponse.md)
- [VoucherWithAdditionalInformationRequest](docs/Model/VoucherWithAdditionalInformationRequest.md)
- [VoucherWithAdditionalInformationResponse](docs/Model/VoucherWithAdditionalInformationResponse.md)
- [VoucherWithUrlRequest](docs/Model/VoucherWithUrlRequest.md)
- [VoucherWithUrlRequestUrlsInner](docs/Model/VoucherWithUrlRequestUrlsInner.md)
- [VoucherWithUrlResponse](docs/Model/VoucherWithUrlResponse.md)
- [WebAddressNameRequest](docs/Model/WebAddressNameRequest.md)
- [WebAddressNameResponse](docs/Model/WebAddressNameResponse.md)
- [WebAddressRequiredRequestSchema](docs/Model/WebAddressRequiredRequestSchema.md)
- [WebPageChannelLanguageVersionRequest](docs/Model/WebPageChannelLanguageVersionRequest.md)
- [WebPageChannelLanguageVersionResponse](docs/Model/WebPageChannelLanguageVersionResponse.md)
- [WebPageChannelLanguageVersionsRequest](docs/Model/WebPageChannelLanguageVersionsRequest.md)
- [WebPageChannelLanguageVersionsResponse](docs/Model/WebPageChannelLanguageVersionsResponse.md)
- [WebPageChannelResponse](docs/Model/WebPageChannelResponse.md)
- [WebPageChannelType](docs/Model/WebPageChannelType.md)
- [WebPageRequest](docs/Model/WebPageRequest.md)
- [WebPageResponse](docs/Model/WebPageResponse.md)
- [WebPageWithAdditionalInformationRequest](docs/Model/WebPageWithAdditionalInformationRequest.md)
- [WebPageWithAdditionalInformationResponse](docs/Model/WebPageWithAdditionalInformationResponse.md)
- [WeekType](docs/Model/WeekType.md)
- [WeekdayNamesType](docs/Model/WeekdayNamesType.md)
- [WeekdayType](docs/Model/WeekdayType.md)
- [WeekdayTypeHoursInner](docs/Model/WeekdayTypeHoursInner.md)
- [WeeklyDateRangeServiceHour](docs/Model/WeeklyDateRangeServiceHour.md)
- [WeeklyDateRangeServiceHourHeading](docs/Model/WeeklyDateRangeServiceHourHeading.md)
- [WeeklyRepetitionType](docs/Model/WeeklyRepetitionType.md)
- [WeeklyUntilFurtherNoticeServiceHour](docs/Model/WeeklyUntilFurtherNoticeServiceHour.md)
- [WellbeingServicesCountyCode](docs/Model/WellbeingServicesCountyCode.md)
- [WellbeingServicesCountyCodeResponse](docs/Model/WellbeingServicesCountyCodeResponse.md)
- [WholeCountry](docs/Model/WholeCountry.md)
- [WholeCountryExceptAland](docs/Model/WholeCountryExceptAland.md)

## Authorization

Authentication schemes defined for the API:
### bearerAuth

- **Type**: Bearer authentication (JWT)

### apiKeyHeader

- **Type**: API key
- **API key parameter name**: x-api-key
- **Location**: HTTP header


## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author



## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `0.1.0`
    - Generator version: `7.22.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
