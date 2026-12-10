# ContainerRegistryRepositoriesTagsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Название репозитория | 
**Tags** | **[]string** | Список имён тегов | 

## Methods

### NewContainerRegistryRepositoriesTagsInner

`func NewContainerRegistryRepositoriesTagsInner(name string, tags []string, ) *ContainerRegistryRepositoriesTagsInner`

NewContainerRegistryRepositoriesTagsInner instantiates a new ContainerRegistryRepositoriesTagsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewContainerRegistryRepositoriesTagsInnerWithDefaults

`func NewContainerRegistryRepositoriesTagsInnerWithDefaults() *ContainerRegistryRepositoriesTagsInner`

NewContainerRegistryRepositoriesTagsInnerWithDefaults instantiates a new ContainerRegistryRepositoriesTagsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *ContainerRegistryRepositoriesTagsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ContainerRegistryRepositoriesTagsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ContainerRegistryRepositoriesTagsInner) SetName(v string)`

SetName sets Name field to given value.


### GetTags

`func (o *ContainerRegistryRepositoriesTagsInner) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *ContainerRegistryRepositoriesTagsInner) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *ContainerRegistryRepositoriesTagsInner) SetTags(v []string)`

SetTags sets Tags field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


