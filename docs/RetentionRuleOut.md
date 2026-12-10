# RetentionRuleOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** | ID правила | 
**RegistryId** | **int32** | ID реестра контейнеров | 
**Name** | **string** | Название правила | 
**AllRepositories** | **bool** | Применять ко всем репозиториям | 
**Repositories** | **[]string** | Список имён репозиториев | 
**KeepLast** | **NullableInt32** | Количество последних сохраняемых образов | 
**KeepWithin** | [**RetentionRulePeriod**](RetentionRulePeriod.md) |  | 
**ProtectTags** | **[]string** | Список тегов, защищённых от удаления | 
**CreatedAt** | **time.Time** | Дата и время создания правила в формате ISO8601 | 
**UpdatedAt** | **time.Time** | Дата и время обновления правила в формате ISO8601 | 

## Methods

### NewRetentionRuleOut

`func NewRetentionRuleOut(id int32, registryId int32, name string, allRepositories bool, repositories []string, keepLast NullableInt32, keepWithin RetentionRulePeriod, protectTags []string, createdAt time.Time, updatedAt time.Time, ) *RetentionRuleOut`

NewRetentionRuleOut instantiates a new RetentionRuleOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRetentionRuleOutWithDefaults

`func NewRetentionRuleOutWithDefaults() *RetentionRuleOut`

NewRetentionRuleOutWithDefaults instantiates a new RetentionRuleOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *RetentionRuleOut) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *RetentionRuleOut) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *RetentionRuleOut) SetId(v int32)`

SetId sets Id field to given value.


### GetRegistryId

`func (o *RetentionRuleOut) GetRegistryId() int32`

GetRegistryId returns the RegistryId field if non-nil, zero value otherwise.

### GetRegistryIdOk

`func (o *RetentionRuleOut) GetRegistryIdOk() (*int32, bool)`

GetRegistryIdOk returns a tuple with the RegistryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistryId

`func (o *RetentionRuleOut) SetRegistryId(v int32)`

SetRegistryId sets RegistryId field to given value.


### GetName

`func (o *RetentionRuleOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *RetentionRuleOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *RetentionRuleOut) SetName(v string)`

SetName sets Name field to given value.


### GetAllRepositories

`func (o *RetentionRuleOut) GetAllRepositories() bool`

GetAllRepositories returns the AllRepositories field if non-nil, zero value otherwise.

### GetAllRepositoriesOk

`func (o *RetentionRuleOut) GetAllRepositoriesOk() (*bool, bool)`

GetAllRepositoriesOk returns a tuple with the AllRepositories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllRepositories

`func (o *RetentionRuleOut) SetAllRepositories(v bool)`

SetAllRepositories sets AllRepositories field to given value.


### GetRepositories

`func (o *RetentionRuleOut) GetRepositories() []string`

GetRepositories returns the Repositories field if non-nil, zero value otherwise.

### GetRepositoriesOk

`func (o *RetentionRuleOut) GetRepositoriesOk() (*[]string, bool)`

GetRepositoriesOk returns a tuple with the Repositories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositories

`func (o *RetentionRuleOut) SetRepositories(v []string)`

SetRepositories sets Repositories field to given value.


### GetKeepLast

`func (o *RetentionRuleOut) GetKeepLast() int32`

GetKeepLast returns the KeepLast field if non-nil, zero value otherwise.

### GetKeepLastOk

`func (o *RetentionRuleOut) GetKeepLastOk() (*int32, bool)`

GetKeepLastOk returns a tuple with the KeepLast field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeepLast

`func (o *RetentionRuleOut) SetKeepLast(v int32)`

SetKeepLast sets KeepLast field to given value.


### SetKeepLastNil

`func (o *RetentionRuleOut) SetKeepLastNil(b bool)`

 SetKeepLastNil sets the value for KeepLast to be an explicit nil

### UnsetKeepLast
`func (o *RetentionRuleOut) UnsetKeepLast()`

UnsetKeepLast ensures that no value is present for KeepLast, not even an explicit nil
### GetKeepWithin

`func (o *RetentionRuleOut) GetKeepWithin() RetentionRulePeriod`

GetKeepWithin returns the KeepWithin field if non-nil, zero value otherwise.

### GetKeepWithinOk

`func (o *RetentionRuleOut) GetKeepWithinOk() (*RetentionRulePeriod, bool)`

GetKeepWithinOk returns a tuple with the KeepWithin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeepWithin

`func (o *RetentionRuleOut) SetKeepWithin(v RetentionRulePeriod)`

SetKeepWithin sets KeepWithin field to given value.


### GetProtectTags

`func (o *RetentionRuleOut) GetProtectTags() []string`

GetProtectTags returns the ProtectTags field if non-nil, zero value otherwise.

### GetProtectTagsOk

`func (o *RetentionRuleOut) GetProtectTagsOk() (*[]string, bool)`

GetProtectTagsOk returns a tuple with the ProtectTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtectTags

`func (o *RetentionRuleOut) SetProtectTags(v []string)`

SetProtectTags sets ProtectTags field to given value.


### GetCreatedAt

`func (o *RetentionRuleOut) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *RetentionRuleOut) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *RetentionRuleOut) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *RetentionRuleOut) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *RetentionRuleOut) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *RetentionRuleOut) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


