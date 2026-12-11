# \ContainerRegistryAPI

All URIs are relative to *https://api.timeweb.cloud*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateRegistry**](ContainerRegistryAPI.md#CreateRegistry) | **Post** /api/v1/container-registry | Создание реестра
[**DeleteRegistry**](ContainerRegistryAPI.md#DeleteRegistry) | **Delete** /api/v1/container-registry/{registry_id} | Удаление реестра
[**GetRegistries**](ContainerRegistryAPI.md#GetRegistries) | **Get** /api/v1/container-registry | Получение списка реестров контейнеров
[**GetRegistry**](ContainerRegistryAPI.md#GetRegistry) | **Get** /api/v1/container-registry/{registry_id} | Получение информации о реестре
[**GetRegistryGcScanReport**](ContainerRegistryAPI.md#GetRegistryGcScanReport) | **Get** /api/v1/container-registry/{registry_id}/gc-scans/{scan_id}/report | Скачивание текстового отчёта сканирования реестра
[**GetRegistryGcScans**](ContainerRegistryAPI.md#GetRegistryGcScans) | **Get** /api/v1/container-registry/{registry_id}/gc-scans | Получение истории сканирований реестра
[**GetRegistryPresets**](ContainerRegistryAPI.md#GetRegistryPresets) | **Get** /api/v1/container-registry/presets | Получение списка тарифов
[**GetRegistryRepositories**](ContainerRegistryAPI.md#GetRegistryRepositories) | **Get** /api/v1/container-registry/{registry_id}/repositories | Получение списка репозиториев
[**GetRegistryRepositoriesTags**](ContainerRegistryAPI.md#GetRegistryRepositoriesTags) | **Get** /api/v1/container-registry/{registry_id}/repositories/tags | Получение списка репозиториев и их тегов
[**GetRegistryRetentionRules**](ContainerRegistryAPI.md#GetRegistryRetentionRules) | **Get** /api/v1/container-registry/{registry_id}/retention-rules | Получение правил политики удаления образов
[**StartRegistryGcScan**](ContainerRegistryAPI.md#StartRegistryGcScan) | **Post** /api/v1/container-registry/{registry_id}/gc-scans | Запуск ручного сканирования реестра
[**UpdateRegistry**](ContainerRegistryAPI.md#UpdateRegistry) | **Patch** /api/v1/container-registry/{registry_id} | Обновление информации о реестре
[**UpdateRegistryRetentionRules**](ContainerRegistryAPI.md#UpdateRegistryRetentionRules) | **Put** /api/v1/container-registry/{registry_id}/retention-rules | Сохранение правил политики удаления образов



## CreateRegistry

> RegistryResponse CreateRegistry(ctx).RegistryIn(registryIn).Execute()

Создание реестра



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
    registryIn := *openapiclient.NewRegistryIn("Name_example") // RegistryIn | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ContainerRegistryAPI.CreateRegistry(context.Background()).RegistryIn(registryIn).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.CreateRegistry``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateRegistry`: RegistryResponse
    fmt.Fprintf(os.Stdout, "Response from `ContainerRegistryAPI.CreateRegistry`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateRegistryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registryIn** | [**RegistryIn**](RegistryIn.md) |  | 

### Return type

[**RegistryResponse**](RegistryResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteRegistry

> DeleteRegistry(ctx, registryId).Execute()

Удаление реестра



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
    registryId := int32(56) // int32 | ID реестра

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    r, err := apiClient.ContainerRegistryAPI.DeleteRegistry(context.Background(), registryId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.DeleteRegistry``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**registryId** | **int32** | ID реестра | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteRegistryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetRegistries

> RegistriesResponse GetRegistries(ctx).Execute()

Получение списка реестров контейнеров



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ContainerRegistryAPI.GetRegistries(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.GetRegistries``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetRegistries`: RegistriesResponse
    fmt.Fprintf(os.Stdout, "Response from `ContainerRegistryAPI.GetRegistries`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetRegistriesRequest struct via the builder pattern


### Return type

[**RegistriesResponse**](RegistriesResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetRegistry

> RegistryResponse GetRegistry(ctx, registryId).Execute()

Получение информации о реестре



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
    registryId := int32(56) // int32 | ID реестра

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ContainerRegistryAPI.GetRegistry(context.Background(), registryId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.GetRegistry``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetRegistry`: RegistryResponse
    fmt.Fprintf(os.Stdout, "Response from `ContainerRegistryAPI.GetRegistry`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**registryId** | **int32** | ID реестра | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetRegistryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**RegistryResponse**](RegistryResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetRegistryGcScanReport

> *os.File GetRegistryGcScanReport(ctx, registryId, scanId).Lang(lang).Tz(tz).Execute()

Скачивание текстового отчёта сканирования реестра



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
    registryId := int32(1) // int32 | ID реестра контейнеров
    scanId := int32(1) // int32 | ID сканирования
    lang := "RU" // string | Язык отчёта (optional) (default to "RU")
    tz := "Europe/Moscow" // string | IANA-таймзона для форматирования даты в отчёте (optional) (default to "Europe/Moscow")

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ContainerRegistryAPI.GetRegistryGcScanReport(context.Background(), registryId, scanId).Lang(lang).Tz(tz).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.GetRegistryGcScanReport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetRegistryGcScanReport`: *os.File
    fmt.Fprintf(os.Stdout, "Response from `ContainerRegistryAPI.GetRegistryGcScanReport`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**registryId** | **int32** | ID реестра контейнеров | 
**scanId** | **int32** | ID сканирования | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetRegistryGcScanReportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **lang** | **string** | Язык отчёта | [default to &quot;RU&quot;]
 **tz** | **string** | IANA-таймзона для форматирования даты в отчёте | [default to &quot;Europe/Moscow&quot;]

### Return type

[***os.File**](*os.File.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetRegistryGcScans

> GcScansListResponse GetRegistryGcScans(ctx, registryId).Limit(limit).Offset(offset).Execute()

Получение истории сканирований реестра



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
    registryId := int32(1) // int32 | ID реестра контейнеров
    limit := int32(10) // int32 | Размер страницы (optional) (default to 10)
    offset := int32(0) // int32 | Смещение страницы (optional) (default to 0)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ContainerRegistryAPI.GetRegistryGcScans(context.Background(), registryId).Limit(limit).Offset(offset).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.GetRegistryGcScans``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetRegistryGcScans`: GcScansListResponse
    fmt.Fprintf(os.Stdout, "Response from `ContainerRegistryAPI.GetRegistryGcScans`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**registryId** | **int32** | ID реестра контейнеров | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetRegistryGcScansRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **int32** | Размер страницы | [default to 10]
 **offset** | **int32** | Смещение страницы | [default to 0]

### Return type

[**GcScansListResponse**](GcScansListResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetRegistryPresets

> SchemasPresetsResponse GetRegistryPresets(ctx).Execute()

Получение списка тарифов



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ContainerRegistryAPI.GetRegistryPresets(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.GetRegistryPresets``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetRegistryPresets`: SchemasPresetsResponse
    fmt.Fprintf(os.Stdout, "Response from `ContainerRegistryAPI.GetRegistryPresets`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetRegistryPresetsRequest struct via the builder pattern


### Return type

[**SchemasPresetsResponse**](SchemasPresetsResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetRegistryRepositories

> RepositoriesResponse GetRegistryRepositories(ctx, registryId).Execute()

Получение списка репозиториев



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
    registryId := int32(56) // int32 | ID реестра

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ContainerRegistryAPI.GetRegistryRepositories(context.Background(), registryId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.GetRegistryRepositories``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetRegistryRepositories`: RepositoriesResponse
    fmt.Fprintf(os.Stdout, "Response from `ContainerRegistryAPI.GetRegistryRepositories`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**registryId** | **int32** | ID реестра | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetRegistryRepositoriesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**RepositoriesResponse**](RepositoriesResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetRegistryRepositoriesTags

> RepositoriesTagsResponse GetRegistryRepositoriesTags(ctx, registryId).Execute()

Получение списка репозиториев и их тегов



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
    registryId := int32(1) // int32 | ID реестра контейнеров

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ContainerRegistryAPI.GetRegistryRepositoriesTags(context.Background(), registryId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.GetRegistryRepositoriesTags``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetRegistryRepositoriesTags`: RepositoriesTagsResponse
    fmt.Fprintf(os.Stdout, "Response from `ContainerRegistryAPI.GetRegistryRepositoriesTags`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**registryId** | **int32** | ID реестра контейнеров | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetRegistryRepositoriesTagsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**RepositoriesTagsResponse**](RepositoriesTagsResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetRegistryRetentionRules

> RetentionRulesListResponse GetRegistryRetentionRules(ctx, registryId).Execute()

Получение правил политики удаления образов



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
    registryId := int32(1) // int32 | ID реестра контейнеров

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ContainerRegistryAPI.GetRegistryRetentionRules(context.Background(), registryId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.GetRegistryRetentionRules``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetRegistryRetentionRules`: RetentionRulesListResponse
    fmt.Fprintf(os.Stdout, "Response from `ContainerRegistryAPI.GetRegistryRetentionRules`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**registryId** | **int32** | ID реестра контейнеров | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetRegistryRetentionRulesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**RetentionRulesListResponse**](RetentionRulesListResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StartRegistryGcScan

> StartGcScanResponse StartRegistryGcScan(ctx, registryId).Execute()

Запуск ручного сканирования реестра



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
    registryId := int32(1) // int32 | ID реестра контейнеров

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ContainerRegistryAPI.StartRegistryGcScan(context.Background(), registryId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.StartRegistryGcScan``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `StartRegistryGcScan`: StartGcScanResponse
    fmt.Fprintf(os.Stdout, "Response from `ContainerRegistryAPI.StartRegistryGcScan`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**registryId** | **int32** | ID реестра контейнеров | 

### Other Parameters

Other parameters are passed through a pointer to a apiStartRegistryGcScanRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**StartGcScanResponse**](StartGcScanResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateRegistry

> RegistryResponse UpdateRegistry(ctx, registryId).RegistryEdit(registryEdit).Execute()

Обновление информации о реестре



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
    registryId := int32(56) // int32 | ID реестра
    registryEdit := *openapiclient.NewRegistryEdit() // RegistryEdit | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ContainerRegistryAPI.UpdateRegistry(context.Background(), registryId).RegistryEdit(registryEdit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.UpdateRegistry``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateRegistry`: RegistryResponse
    fmt.Fprintf(os.Stdout, "Response from `ContainerRegistryAPI.UpdateRegistry`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**registryId** | **int32** | ID реестра | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateRegistryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **registryEdit** | [**RegistryEdit**](RegistryEdit.md) |  | 

### Return type

[**RegistryResponse**](RegistryResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateRegistryRetentionRules

> RetentionRulesResponse UpdateRegistryRetentionRules(ctx, registryId).UpdateRetentionRulesIn(updateRetentionRulesIn).Execute()

Сохранение правил политики удаления образов



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
    registryId := int32(1) // int32 | ID реестра контейнеров
    updateRetentionRulesIn := *openapiclient.NewUpdateRetentionRulesIn([]openapiclient.RetentionRuleIn{*openapiclient.NewRetentionRuleIn("Name_example", false, []string{"Repositories_example"}, []string{"ProtectTags_example"})}) // UpdateRetentionRulesIn | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ContainerRegistryAPI.UpdateRegistryRetentionRules(context.Background(), registryId).UpdateRetentionRulesIn(updateRetentionRulesIn).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ContainerRegistryAPI.UpdateRegistryRetentionRules``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateRegistryRetentionRules`: RetentionRulesResponse
    fmt.Fprintf(os.Stdout, "Response from `ContainerRegistryAPI.UpdateRegistryRetentionRules`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**registryId** | **int32** | ID реестра контейнеров | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateRegistryRetentionRulesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateRetentionRulesIn** | [**UpdateRetentionRulesIn**](UpdateRetentionRulesIn.md) |  | 

### Return type

[**RetentionRulesResponse**](RetentionRulesResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

