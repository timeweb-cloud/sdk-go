# StartGcScanResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ResponseId** | Pointer to **string** | ID запроса | [optional] 
**IsRunning** | **bool** | Признак выполняющегося сканирования реестра | 

## Methods

### NewStartGcScanResponse

`func NewStartGcScanResponse(isRunning bool, ) *StartGcScanResponse`

NewStartGcScanResponse instantiates a new StartGcScanResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStartGcScanResponseWithDefaults

`func NewStartGcScanResponseWithDefaults() *StartGcScanResponse`

NewStartGcScanResponseWithDefaults instantiates a new StartGcScanResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResponseId

`func (o *StartGcScanResponse) GetResponseId() string`

GetResponseId returns the ResponseId field if non-nil, zero value otherwise.

### GetResponseIdOk

`func (o *StartGcScanResponse) GetResponseIdOk() (*string, bool)`

GetResponseIdOk returns a tuple with the ResponseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponseId

`func (o *StartGcScanResponse) SetResponseId(v string)`

SetResponseId sets ResponseId field to given value.

### HasResponseId

`func (o *StartGcScanResponse) HasResponseId() bool`

HasResponseId returns a boolean if a field has been set.

### GetIsRunning

`func (o *StartGcScanResponse) GetIsRunning() bool`

GetIsRunning returns the IsRunning field if non-nil, zero value otherwise.

### GetIsRunningOk

`func (o *StartGcScanResponse) GetIsRunningOk() (*bool, bool)`

GetIsRunningOk returns a tuple with the IsRunning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsRunning

`func (o *StartGcScanResponse) SetIsRunning(v bool)`

SetIsRunning sets IsRunning field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


