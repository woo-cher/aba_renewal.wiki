### :heavy_check_mark: 단일 그룹에 대한 유효성 검사

 - 검사 대상 필드가 단일 그룹인 경우, 도메인 필드 부분에 검사할 유효성에 대해 명시
 - 컨트롤러 레벨에서 @Valid 어노테이션을 통해, 명시한 필드를 검사하고 결과를 담아 뷰에 리턴하여 처리
<br>

**(Domain.java)**
```
public class Post extends ModelMapper {
    @NotBlank(message = "제목을 입력하세요")
    private String title;
    @NotBlank(message = "내용을 입력하세요")
    private String contents;
    @NotNull(message = "게시글 유형을 선택하세요")
    private PostType postType;
    @Builder.Default
    private String hits = "0";
    private User register;
}

```

**(DomainController.java)**
```
@Controller

public class PostController {
    @RequestMapping(value = {"/create", "/update"}, method = RequestMethod.POST)
    private ModelAndView create(@ModelAttribute @Valid Post post, BindingResult bindingResult, HttpServletRequest request) {
        log.info("post : {}", post);

        StringBuffer requestUrl = request.getRequestURL();
        boolean isUpdate = requestUrl.toString().contains("update");

        if (bindingResult.hasErrors()) {
            List<FieldError> errors = bindingResult.getFieldErrors();

            mv.addObject("errors", errors);
            mv.addObject("post", post);
            mv.addObject("isUpdate", isUpdate);

            return mv;
        }

        HttpSession session = request.getSession();
        User register = (User) session.getAttribute("sessionUser");

        post.setRegister(register);

        int row = isUpdate ? postService.updatePost(post) : postService.createPost(post);
        mv.setViewName("redirect:/posts");

        return mv;
    }
}
```

### :heavy_check_mark: 멀티 그룹에 대한 유효성 검사

 - 검사 대상 필드가 멀티 그룹인 경우, 인터페이스로 그룹을 매핑
 - 필드 부분에서 그룹을 명시하고, validation 시 group 명을 지정하여 해당 그룹만 검사하도록 처리함

```
Validation.buildDefaultValidatorFactory().getValidator().validate(domain, group);
```
<br>

```
public class Offer extends ModelMapper {
    @NotBlank(message = "보증금을 알려주세요")
    private String deposit;
    @NotBlank(message = "월세를 알려주세요", groups = {RentalGroup.class, OfficeGroup.class})
    private String monthlyPrice;
    @NotBlank(message = "관리비를 알려주세요", groups = {RentalGroup.class, OfficeGroup.class})
    private String managementPrice;

    @NotBlank(message = "융자금을 알려주세요", groups = SaleGroup.class)
    private String loan;
    @NotBlank(message = "매매가를 알려주세요", groups = SaleGroup.class)
    private String salePrice;
    @NotBlank(message = "투자금액을 알려주세요", groups = SaleGroup.class)
    private String investmentMoney;
    @NotBlank(message = "이자를 알려주세요", groups = SaleGroup.class)
    private String interest;
    @NotBlank(message = "월수익을 알려주세요", groups = SaleGroup.class)
    private String monthlyProfit;

    @NotBlank(message = "권시비를 알려주세요", groups = OfficeGroup.class)
    private String suppliesPrice;
}
```