# View 처리

### :heavy_check_mark: jsp 관련 설정

 - 클라이언트에게 제공할 View 를 .jsp 로 제공하기 위한 사전 설정

<br>

```
(.properties)

# For `jsp`
spring.mvc.view.prefix=/WEB-INF/jsp/
spring.mvc.view.suffix=.jsp
```

### :heavy_check_mark: 단순 페이지 요청

 - DB 에 저장된 데이터 없이 **단순 페이지 요청**은 View **파일명 리턴**

```
@Controller
@RequestMapping("/admin")
public class AdminController {

    @RequestMapping("")
    public String index() {
        return "admin/admin";
    }
}
```


### :heavy_check_mark: VO 가 필요한 페이지 뷰

 - 특정 도메인 데이터가 필요한 페이지 요청은 **ModelAndView** 객체로 페이지에 Attribute 를 주입해서 리턴


```
@Controller
@RequestMapping("/admin")
public class AdminController {

    @Autowired
    private ModelAndView mv;

    @RequestMapping({"/offers", "/offers/{view}"})
    public ModelAndView manageOffer(@PathVariable(required = false) String view) {
        view = view == null ? "offers" : view;

        mv.setViewName("admin/manage/offer/management");
        mv.addObject("view", view);
        mv.addObject("offerTypes", OfferType.values());
        mv.addObject("dealTypes", DealType.values());
        mv.addObject("options", OptionType.values());

        return mv;
    }
}
```
