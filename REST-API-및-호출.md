### :heavy_check_mark: API (Back)

 - `Front` 영역에서 새로 고침 없이 **비동기 방식**으로 데이터를 가져와야 할 경우
 - 이에 따라, View 를 제공하는 형태가 아닌 `Data`를 리턴 하도록 REST API 개발
<br>

```
@RestController
@RequestMapping("/apis")
@Slf4j
public class KakaoMapApi {

    @Autowired
    private MapService service;

    @Autowired
    private KakaoRestApiHelper helper;

    @RequestMapping(value = "/overlays", method = RequestMethod.POST)
    public List<Overlay> overlays(@RequestBody MapFiltersDto dto) {
        log.info("dto : {}", dto);
        return service.getOverlays(dto);
    }

    @RequestMapping(value = "/overlays/{id}", method = RequestMethod.GET)
    public Overlay coordinates(@PathVariable int id) {
        return service.getOverlay(id);
    }

    @RequestMapping(value = "/overlays")
    public List<Overlay> overlaysByKeyword(@RequestParam(value = "keyword") String keyword) {
        return service.getOverlayByKeyword(keyword);
    }

    @RequestMapping(value = "/kakao/address")
    public String searchAddress(@RequestParam(value = "keyword") String address) throws Exception {
        return helper.getPlaceGeoByKeyword(address).getBody();
    }
}

```

### :heavy_check_mark: API Call (Front)

 - Back-end 영역에서 만든 API 의 endpoint 및 올바른 http method 로 요청하여 데이터를 가져와 비동기로 처리
<br>

```
$.ajax({
    url: '/apis/overlays',
    type: 'POST',
    async: false,
    contentType: 'application/json',
    data: addFiltersOfReqBody(requestBody),
    success: function (overlays) {
        result = overlays;
    },
    error: ajaxError
});
```