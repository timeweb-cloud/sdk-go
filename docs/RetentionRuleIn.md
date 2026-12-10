# RetentionRuleIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** | ID существующего правила (опускается для нового правила) | [optional] 
**Name** | **string** | Название правила | 
**AllRepositories** | **bool** | Применять правило ко всем репозиториям реестра | 
**Repositories** | **[]string** | Список имён репозиториев (пустой, если all_repositories &#x3D; true) | 
**KeepLast** | Pointer to **NullableInt32** | Количество последних образов, которые необходимо сохранить | [optional] 
**KeepWithin** | Pointer to [**RetentionRulePeriod**](RetentionRulePeriod.md) |  | [optional] 
**ProtectTags** | **[]string** | Список тегов, защищённых от удаления | 

## Methods

### NewRetentionRuleIn

`func NewRetentionRuleIn(name string, allRepositories bool, repositories []string, protectTags []string, ) *RetentionRuleIn`

NewRetentionRuleIn instantiates a new RetentionRuleIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRetentionRuleInWithDefaults

`func NewRetentionRuleInWithDefaults() *RetentionRuleIn`

NewRetentionRuleInWithDefaults instantiates a new RetentionRuleIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *RetentionRuleIn) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *RetentionRuleIn) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *RetentionRuleIn) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *RetentionRuleIn) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *RetentionRuleIn) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *RetentionRuleIn) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *RetentionRuleIn) SetName(v string)`

SetName sets Name field to given value.


### GetAllRepositories

`func (o *RetentionRuleIn) GetAllRepositories() bool`

GetAllRepositories returns the AllRepositories field if non-nil, zero value otherwise.

### GetAllRepositoriesOk

`func (o *RetentionRuleIn) GetAllRepositoriesOk() (*bool, bool)`

GetAllRepositoriesOk returns a tuple with the AllRepositories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllRepositories

`func (o *RetentionRuleIn) SetAllRepositories(v bool)`

SetAllRepositories sets AllRepositories field to given value.


### GetRepositories

`func (o *RetentionRuleIn) GetRepositories() []string`

GetRepositories returns the Repositories field if non-nil, zero value otherwise.

### GetRepositoriesOk

`func (o *RetentionRuleIn) GetRepositoriesOk() (*[]string, bool)`

GetRepositoriesOk returns a tuple with the Repositories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositories

`func (o *RetentionRuleIn) SetRepositories(v []string)`

SetRepositories sets Repositories field to given value.


### GetKeepLast

`func (o *RetentionRuleIn) GetKeepLast() int32`

GetKeepLast returns the KeepLast field if non-nil, zero value otherwise.

### GetKeepLastOk

`func (o *RetentionRuleIn) GetKeepLastOk() (*int32, bool)`

GetKeepLastOk returns a tuple with the KeepLast field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeepLast

`func (o *RetentionRuleIn) SetKeepLast(v int32)`

SetKeepLast sets KeepLast field to given value.

### HasKeepLast

`func (o *RetentionRuleIn) HasKeepLast() bool`

HasKeepLast returns a boolean if a field has been set.

### SetKeepLastNil

`func (o *RetentionRuleIn) SetKeepLastNil(b bool)`

 SetKeepLastNil sets the value for KeepLast to be an explicit nil

### UnsetKeepLast
`func (o *RetentionRuleIn) UnsetKeepLast()`

UnsetKeepLast ensures that no value is present for KeepLast, not even an explicit nil
### GetKeepWithin

`func (o *RetentionRuleIn) GetKeepWithin() RetentionRulePeriod`

GetKeepWithin returns the KeepWithin field if non-nil, zero value otherwise.

### GetKeepWithinOk

`func (o *RetentionRuleIn) GetKeepWithinOk() (*RetentionRulePeriod, bool)`

GetKeepWithinOk returns a tuple with the KeepWithin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeepWithin

`func (o *RetentionRuleIn) SetKeepWithin(v RetentionRulePeriod)`

SetKeepWithin sets KeepWithin field to given value.

### HasKeepWithin

`func (o *RetentionRuleIn) HasKeepWithin() bool`

HasKeepWithin returns a boolean if a field has been set.

### GetProtectTags

`func (o *RetentionRuleIn) GetProtectTags() []string`

GetProtectTags returns the ProtectTags field if non-nil, zero value otherwise.

### GetProtectTagsOk

`func (o *RetentionRuleIn) GetProtectTagsOk() (*[]string, bool)`

GetProtectTagsOk returns a tuple with the ProtectTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtectTags

`func (o *RetentionRuleIn) SetProtectTags(v []string)`

SetProtectTags sets ProtectTags field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


