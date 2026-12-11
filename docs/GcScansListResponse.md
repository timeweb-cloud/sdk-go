# GcScansListResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ResponseId** | Pointer to **string** | ID запроса | [optional] 
**Meta** | [**Meta2**](Meta2.md) |  | 
**IsRunning** | **bool** | Признак выполняющегося в данный момент сканирования реестра | 
**GcScans** | [**[]GcScanOut**](GcScanOut.md) | Список завершённых ручных сканирований реестра | 

## Methods

### NewGcScansListResponse

`func NewGcScansListResponse(meta Meta2, isRunning bool, gcScans []GcScanOut, ) *GcScansListResponse`

NewGcScansListResponse instantiates a new GcScansListResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGcScansListResponseWithDefaults

`func NewGcScansListResponseWithDefaults() *GcScansListResponse`

NewGcScansListResponseWithDefaults instantiates a new GcScansListResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResponseId

`func (o *GcScansListResponse) GetResponseId() string`

GetResponseId returns the ResponseId field if non-nil, zero value otherwise.

### GetResponseIdOk

`func (o *GcScansListResponse) GetResponseIdOk() (*string, bool)`

GetResponseIdOk returns a tuple with the ResponseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponseId

`func (o *GcScansListResponse) SetResponseId(v string)`

SetResponseId sets ResponseId field to given value.

### HasResponseId

`func (o *GcScansListResponse) HasResponseId() bool`

HasResponseId returns a boolean if a field has been set.

### GetMeta

`func (o *GcScansListResponse) GetMeta() Meta2`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *GcScansListResponse) GetMetaOk() (*Meta2, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *GcScansListResponse) SetMeta(v Meta2)`

SetMeta sets Meta field to given value.


### GetIsRunning

`func (o *GcScansListResponse) GetIsRunning() bool`

GetIsRunning returns the IsRunning field if non-nil, zero value otherwise.

### GetIsRunningOk

`func (o *GcScansListResponse) GetIsRunningOk() (*bool, bool)`

GetIsRunningOk returns a tuple with the IsRunning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsRunning

`func (o *GcScansListResponse) SetIsRunning(v bool)`

SetIsRunning sets IsRunning field to given value.


### GetGcScans

`func (o *GcScansListResponse) GetGcScans() []GcScanOut`

GetGcScans returns the GcScans field if non-nil, zero value otherwise.

### GetGcScansOk

`func (o *GcScansListResponse) GetGcScansOk() (*[]GcScanOut, bool)`

GetGcScansOk returns a tuple with the GcScans field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcScans

`func (o *GcScansListResponse) SetGcScans(v []GcScanOut)`

SetGcScans sets GcScans field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


