# 데이터베이스 계층 접근

### 1. Database Connetion

 - Spring properties 파일에 저장된 DB 정보 및 사용자 정보를 가지고 Config 클래스를 작성함
 - Mybatis 사용을 위해서 Query 매핑 파일(.xml)과 설정 파일에 대한 디렉터리 위치를 명시함 디렉터리 위치를 명시함.

<br>

```
@Configuration
@PropertySource("classpath:/application.properties")
public class DatabaseConfig {

    @Bean(name = "dataSource")
    @Primary
    @ConfigurationProperties(prefix = "spring.datasource")
    public DataSource dataSource() {
        return DataSourceBuilder.create().build();
    }

    @Bean(name = "sqlSessionFactory")
    @Primary
    public SqlSessionFactory sqlSessionFactory(@Qualifier("dataSource") DataSource dataSource) throws Exception {
        SqlSessionFactoryBean sqlSessionFactoryBean = new SqlSessionFactoryBean();
        sqlSessionFactoryBean.setDataSource(dataSource);
        PathMatchingResourcePatternResolver resolver = new PathMatchingResourcePatternResolver();
        sqlSessionFactoryBean.setMapperLocations(resolver.getResources("classpath:database/sqlmap/*.xml"));
        sqlSessionFactoryBean.setConfigLocation(resolver.getResource("classpath:database/mybatis-config.xml"));
        return sqlSessionFactoryBean.getObject();
    }

    @Bean(name = "sqlSessionTemplate")
    @Primary
    public SqlSessionTemplate sqlSessionTemplate(@Qualifier("sqlSessionFactory") SqlSessionFactory sqlSessionFactory) {
        return new SqlSessionTemplate(sqlSessionFactory);
    }
}
```

### 2. Repository

 - Bean으로 등록한 DB 객체를 Repository 에서 DI 해서, 아래와 같은 유형으로 호출

<br>

```
@Repository
public class DomainRepository {

    @Autowired
    protected SqlSession sqlSession;

    public int insert(DTO dto) {
        ...
    }

    public DTO findById(String id) {
        ...
    }

    public int update(DTO dto) {
        ...
    }

    public int delete(String userId) {
        ...
    }
}
```

### 3. Query Mapping (Mybatis)

 - 도메인에 대한 Alias 를 지정하고, 매퍼 파일(.xml)에서 <resultMap> 을 통한 타입 매핑 설정함
 - 타 도메인과 관계가 있는 객체의 경우, 위 매핑 부분에 <association> 속성을 지정

<br>

```
( mapper.xml 예 )

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD MAPPER 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="model.Offer">

    <!-- Mapper -->
    <resultMap id="offer" type="Offer">
        <id property="id" column="id" />
        <result property="..." column="..." />
        <association property="offerAddress" resultMap="offerAddress" />
    </resultMap>

    <resultMap id="offerAddress" type="OfferAddress">
        <id property="offerId" column="offer_id" />
        ...
    </resultMap>

    <select id="selectOffersInRectByFilters" parameterType="MapFiltersDto" resultMap="offer">
        SELECT * FROM offers AS ofs <include refid="offerJoin" />
        WHERE <include refid="latitudeQualify" />
        AND   <include refid="longitudeQualify" />
        AND   status = 'ON'
        <include refid="filtersQuery" />
    </select>

    ...

    <update id="updateThumbnailById" parameterType="offer">
        UPDATE offers SET thumbnail = #{thumbnail} WHERE id = #{id}
    </update>
```


### 4. Transaction

 - DB Access 및 비즈니스 로직이 여러 작업으로 묶여 있는 경우, Transaction 처리하여 하나의 논리적 단위로 처리 **(예: 매물 등록, 결제 관련 등)**

<br>

```
    @Transactional
    public int createPayment(Payment payment) {
        ...
    }
```