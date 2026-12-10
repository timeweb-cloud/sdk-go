# RepositoriesTagsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ResponseId** | Pointer to **string** | ID запроса | [optional] 
**Meta** | [**Meta1**](Meta1.md) |  | 
**ContainerRegistryRepositoriesTags** | [**[]ContainerRegistryRepositoriesTagsInner**](ContainerRegistryRepositoriesTagsInner.md) | Список репозиториев и их тегов | 

## Methods

### NewRepositoriesTagsResponse

`func NewRepositoriesTagsResponse(meta Meta1, containerRegistryRepositoriesTags []ContainerRegistryRepositoriesTagsInner, ) *RepositoriesTagsResponse`

NewRepositoriesTagsResponse instantiates a new RepositoriesTagsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRepositoriesTagsResponseWithDefaults

`func NewRepositoriesTagsResponseWithDefaults() *RepositoriesTagsResponse`

NewRepositoriesTagsResponseWithDefaults instantiates a new RepositoriesTagsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResponseId

`func (o *RepositoriesTagsResponse) GetResponseId() string`

GetResponseId returns the ResponseId field if non-nil, zero value otherwise.

### GetResponseIdOk

`func (o *RepositoriesTagsResponse) GetResponseIdOk() (*string, bool)`

GetResponseIdOk returns a tuple with the ResponseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponseId

`func (o *RepositoriesTagsResponse) SetResponseId(v string)`

SetResponseId sets ResponseId field to given value.

### HasResponseId

`func (o *RepositoriesTagsResponse) HasResponseId() bool`

HasResponseId returns a boolean if a field has been set.

### GetMeta

`func (o *RepositoriesTagsResponse) GetMeta() Meta1`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *RepositoriesTagsResponse) GetMetaOk() (*Meta1, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *RepositoriesTagsResponse) SetMeta(v Meta1)`

SetMeta sets Meta field to given value.


### GetContainerRegistryRepositoriesTags

`func (o *RepositoriesTagsResponse) GetContainerRegistryRepositoriesTags() []ContainerRegistryRepositoriesTagsInner`

GetContainerRegistryRepositoriesTags returns the ContainerRegistryRepositoriesTags field if non-nil, zero value otherwise.

### GetContainerRegistryRepositoriesTagsOk

`func (o *RepositoriesTagsResponse) GetContainerRegistryRepositoriesTagsOk() (*[]ContainerRegistryRepositoriesTagsInner, bool)`

GetContainerRegistryRepositoriesTagsOk returns a tuple with the ContainerRegistryRepositoriesTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainerRegistryRepositoriesTags

`func (o *RepositoriesTagsResponse) SetContainerRegistryRepositoriesTags(v []ContainerRegistryRepositoriesTagsInner)`

SetContainerRegistryRepositoriesTags sets ContainerRegistryRepositoriesTags field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


