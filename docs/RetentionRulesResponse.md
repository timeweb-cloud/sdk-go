# RetentionRulesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ResponseId** | Pointer to **string** | ID запроса | [optional] 
**Meta** | [**Meta1**](Meta1.md) |  | 
**RetentionRules** | [**[]RetentionRuleOut**](RetentionRuleOut.md) | Список правил политики удаления | 

## Methods

### NewRetentionRulesResponse

`func NewRetentionRulesResponse(meta Meta1, retentionRules []RetentionRuleOut, ) *RetentionRulesResponse`

NewRetentionRulesResponse instantiates a new RetentionRulesResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRetentionRulesResponseWithDefaults

`func NewRetentionRulesResponseWithDefaults() *RetentionRulesResponse`

NewRetentionRulesResponseWithDefaults instantiates a new RetentionRulesResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResponseId

`func (o *RetentionRulesResponse) GetResponseId() string`

GetResponseId returns the ResponseId field if non-nil, zero value otherwise.

### GetResponseIdOk

`func (o *RetentionRulesResponse) GetResponseIdOk() (*string, bool)`

GetResponseIdOk returns a tuple with the ResponseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponseId

`func (o *RetentionRulesResponse) SetResponseId(v string)`

SetResponseId sets ResponseId field to given value.

### HasResponseId

`func (o *RetentionRulesResponse) HasResponseId() bool`

HasResponseId returns a boolean if a field has been set.

### GetMeta

`func (o *RetentionRulesResponse) GetMeta() Meta1`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *RetentionRulesResponse) GetMetaOk() (*Meta1, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *RetentionRulesResponse) SetMeta(v Meta1)`

SetMeta sets Meta field to given value.


### GetRetentionRules

`func (o *RetentionRulesResponse) GetRetentionRules() []RetentionRuleOut`

GetRetentionRules returns the RetentionRules field if non-nil, zero value otherwise.

### GetRetentionRulesOk

`func (o *RetentionRulesResponse) GetRetentionRulesOk() (*[]RetentionRuleOut, bool)`

GetRetentionRulesOk returns a tuple with the RetentionRules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetentionRules

`func (o *RetentionRulesResponse) SetRetentionRules(v []RetentionRuleOut)`

SetRetentionRules sets RetentionRules field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


