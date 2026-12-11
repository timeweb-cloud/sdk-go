# GcScanOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** | ID сканирования | 
**RanAt** | **time.Time** | Дата и время запуска сканирования в формате ISO8601 | 

## Methods

### NewGcScanOut

`func NewGcScanOut(id int32, ranAt time.Time, ) *GcScanOut`

NewGcScanOut instantiates a new GcScanOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGcScanOutWithDefaults

`func NewGcScanOutWithDefaults() *GcScanOut`

NewGcScanOutWithDefaults instantiates a new GcScanOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GcScanOut) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GcScanOut) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GcScanOut) SetId(v int32)`

SetId sets Id field to given value.


### GetRanAt

`func (o *GcScanOut) GetRanAt() time.Time`

GetRanAt returns the RanAt field if non-nil, zero value otherwise.

### GetRanAtOk

`func (o *GcScanOut) GetRanAtOk() (*time.Time, bool)`

GetRanAtOk returns a tuple with the RanAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRanAt

`func (o *GcScanOut) SetRanAt(v time.Time)`

SetRanAt sets RanAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


