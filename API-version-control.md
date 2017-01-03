- new a v2 controller
```
type AppV2Controller struct {
}
func (this *AppV2Controller) CheckVersion(request api.ApiRequest) api.ApiResponse {
	logs.Debug(request.Id)
	logs.Debug(request.Data["versionCode"])
	var response api.ApiResponse
	response.Data = make(map[string]interface{})
	response.Data["versionName"] = "version name 2.0"
	return response
}
```

- edit router.go, register controller with key(combine controller name(app) with version(v2)) and value(the new controller(AppV2Controller))
```
goxapi.RegController("appv2", controllers.AppV2Controller{})
```

- test
```
http://localhost:8080/v2/app/check-version
```