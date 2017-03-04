### API version control
- App.go exists AppController
- The new API need to response incompatible values

### New v2 controller
```
type AppV2Controller struct {
}
func (this *AppV2Controller) CheckVersion(request api.ApiRequest) api.ApiResponse {
	var response api.ApiResponse
	response.Data = make(map[string]interface{})
	response.Data["versionName"] = "version name 2.0"
	return response
}
```

### Register controller
> edit router.go, register controller with key(combine controller name(app) with version(v2)) and value(the new controller(AppV2Controller))

```
beegoapix.RegController("appv2", controllers.AppV2Controller{})
```

### Test
```
http://localhost:8080/v2/app/check-version
```