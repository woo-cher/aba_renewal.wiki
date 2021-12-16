# 도메인이 여러 타입으로 분류되는 경우

### :heavy_check_mark: Enum 을 이용한 타입 분류

 - Enum 클래스를 이용해서 (코드, 값) 형태를 취해 타입에 대한 부분을 정의함

<br>

**(부동산 매물 타입 경우 예)**
```
package com.abacorp.aba.model.type;

import com.abacorp.aba.model.mapper.TypeMapper;

public enum OfferType implements TypeMapper {

    UNKNOWN("UNKNOWN"),

    ONE_ROOM("원룸"),
    TWO_THREE_ROOM("투∙쓰리룸"),
    EFFICIENCY_APT("오피스텔"),
    APT("아파트"),
    SHOP("상가"),
    HOUSING("주택"),
    OFFICE("사무실");
//    BUILDING("건물"),
//    LAND("토지");

    private String value;

    OfferType(String value) {
        this.value = value;
    }

    @Override
    public String getValue() {
        return value;
    }

    @Override
    public String getCode() {
        return name();
    }

    public static OfferType create(String code) {
        for (OfferType offerType : values()) {
            if (offerType.getCode().equals(code)) {
                return offerType;
            }
        }

        return UNKNOWN;
    }

    @Override
    public String toString() {
        return "OfferType {" +
                "value='" + value + '\'' +
                '}';
    }
}

```

### :heavy_check_mark: DB 와 데이터 타입 매핑 방법

 - DB Schema 작성 시, Type 필드를 Enum 형태로 지정하고 분류해 놓은 코드 값으로 매핑