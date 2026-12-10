# RetentionRulesListResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ResponseId** | Pointer to **string** | ID запроса | [optional] 
**Meta** | [**Meta1**](Meta1.md) |  | 
**IsSyncing** | **bool** | Признак выполняющейся синхронизации политик удаления | 
**RetentionRules** | [**[]RetentionRuleOut**](RetentionRuleOut.md) | Список правил политики удаления | 

## Methods

### NewRetentionRulesListResponse

`func NewRetentionRulesListResponse(meta Meta1, isSyncing bool, retentionRules []RetentionRuleOut, ) *RetentionRulesListResponse`

NewRetentionRulesListResponse instantiates a new RetentionRulesListResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRetentionRulesListResponseWithDefaults

`func NewRetentionRulesListResponseWithDefaults() *RetentionRulesListResponse`

NewRetentionRulesListResponseWithDefaults instantiates a new RetentionRulesListResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResponseId

`func (o *RetentionRulesListResponse) GetResponseId() string`

GetResponseId returns the ResponseId field if non-nil, zero value otherwise.

### GetResponseIdOk

`func (o *RetentionRulesListResponse) GetResponseIdOk() (*string, bool)`

GetResponseIdOk returns a tuple with the ResponseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponseId

`func (o *RetentionRulesListResponse) SetResponseId(v string)`

SetResponseId sets ResponseId field to given value.

### HasResponseId

`func (o *RetentionRulesListResponse) HasResponseId() bool`

HasResponseId returns a boolean if a field has been set.

### GetMeta

`func (o *RetentionRulesListResponse) GetMeta() Meta1`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *RetentionRulesListResponse) GetMetaOk() (*Meta1, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *RetentionRulesListResponse) SetMeta(v Meta1)`

SetMeta sets Meta field to given value.


### GetIsSyncing

`func (o *RetentionRulesListResponse) GetIsSyncing() bool`

GetIsSyncing returns the IsSyncing field if non-nil, zero value otherwise.

### GetIsSyncingOk

`func (o *RetentionRulesListResponse) GetIsSyncingOk() (*bool, bool)`

GetIsSyncingOk returns a tuple with the IsSyncing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSyncing

`func (o *RetentionRulesListResponse) SetIsSyncing(v bool)`

SetIsSyncing sets IsSyncing field to given value.


### GetRetentionRules

`func (o *RetentionRulesListResponse) GetRetentionRules() []RetentionRuleOut`

GetRetentionRules returns the RetentionRules field if non-nil, zero value otherwise.

### GetRetentionRulesOk

`func (o *RetentionRulesListResponse) GetRetentionRulesOk() (*[]RetentionRuleOut, bool)`

GetRetentionRulesOk returns a tuple with the RetentionRules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetentionRules

`func (o *RetentionRulesListResponse) SetRetentionRules(v []RetentionRuleOut)`

SetRetentionRules sets RetentionRules field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


