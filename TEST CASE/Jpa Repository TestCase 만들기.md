---
tags:
  - JPA
---

# Jpa Repository TestCase 만들기

Repository 부분만 테스트해 봤습니다.

먼저 test/resources/application-test.yml을 만듭니다.

```
#스프링 설정
spring:
  profiles:
    active: test
  jpa:
    hibernate:
      ddl-auto: create-drop
    properties:
      hibernate:
        format_sql: true
    show_sql: true
    generate-ddl: true
    database-platform: org.hibernate.dialect.MySQL8Dialect

# datasource설정
datasource:
    driver-class-name: org.h2.Driver
    url: jdbc:h2:mem:memberdb;DB_CLOSE_DELAY=-1;MODE=MySQL
    username: sa
    password:
```

- 테스트 케이스 전용 디비를 설정합니다. H2 메모리 디비를 씁니다.

Entity

```java
@Getter
@NoArgsConstructor
@Entity
@Table(name = "tb_goods_meta_master")
public class GoodsMetaMasterEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "master_seq")
    private Long masterSeq;

    @Column(name = "meta_name")
    private String metaName; // '메타명'

    @Column(name = "meta_code")
    private String metaCode; // '코드'

    @Column(name = "input_type")
    private String inputType; //'html input type'

    @ColumnDefault(value = "'Y'")
    @Enumerated(EnumType.STRING)
    @Column(name = "is_goods")
    private UseYnEnum isGoods; // '자재 마스터 여부(N이면 콘텐츠 마스터)'

    @ColumnDefault(value = "'Y'")
    @Column(name = "conts_gubun")
    private String contsGubun; // '콘텐츠 구분'

    private Integer orders; //'순서'

    @ColumnDefault(value = "'N'")
    @Enumerated(EnumType.STRING)
    @Column(name = "must_save_yn")
    private UseYnEnum mustSaveYn;  //'필수저장여부'

    @ColumnDefault(value = "'Y'")
    @Enumerated(EnumType.STRING)
    @Column(name = "use_yn")
    private UseYnEnum useYn; //'사용여부'

    @ColumnDefault(value = "'N'")
    @Enumerated(EnumType.STRING)
    @Column(name = "base_yn")
    private UseYnEnum baseYn;  //'기본속성여부'

    @ColumnDefault(value = "'N'")
    @Enumerated(EnumType.STRING)
    @Column(name = "auto_yn")
    private UseYnEnum autoYn; // '자동생성여부'

    @ColumnDefault(value = "'N'")
    @Enumerated(EnumType.STRING)
    @Column(name = "display_yn")
    private UseYnEnum displayYn; //'자재등록 화면 노출여부'

    @CreationTimestamp
    @Column(name = "cre_dtime")
    private LocalDateTime creDtime; // '등록일시'

    @Column(name = "cre_id")
    private String creId; //'등록자'

    @Column(name = "cre_ip")
    private String creIp; //'등록ip'

    @UpdateTimestamp
    @Column(name = "upd_dtime")
    private LocalDateTime updDtime; // '수정일시'

    @Column(name = "upd_id")
    private String updId; //'수정자'

    @Column(name = "upd_ip")
    private String updIp; //'수정ip'

    @Builder
    public GoodsMetaMasterEntity(Long masterSeq, String metaName, String metaCode, String inputType, UseYnEnum isGoods, String contsGubun, Integer orders, UseYnEnum mustSaveYn, UseYnEnum useYn, UseYnEnum baseYn, UseYnEnum autoYn, UseYnEnum displayYn, LocalDateTime creDtime, String creId, String creIp, LocalDateTime updDtime, String updId, String updIp) {
        this.masterSeq = masterSeq;
        this.metaName = metaName;
        this.metaCode = metaCode;
        this.inputType = inputType;
        this.isGoods = isGoods;
        this.contsGubun = contsGubun;
        this.orders = orders;
        this.mustSaveYn = mustSaveYn;
        this.useYn = useYn;
        this.baseYn = baseYn;
        this.autoYn = autoYn;
        this.displayYn = displayYn;
        this.creDtime = creDtime;
        this.creId = creId;
        this.creIp = creIp;
        this.updDtime = updDtime;
        this.updId = updId;
        this.updIp = updIp;
    }
}
```

Repository

```java
@Repository
public interface GoodsMetaMasterJpaRepository extends JpaRepository<GoodsMetaMasterEntity, Long> {

    GoodsMetaMasterEntity findByMasterSeq(Long masterSeq);

    Optional<GoodsMetaMasterEntity> findByMetaCode(String metaCode);

}
```

TestCase 작성

```java
@DataJpaTest
@TestPropertySource(locations = "classpath:application-test.yml")
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class GoodsMetaMasterJpaRepository2Test {

    @Autowired
    GoodsMetaMasterJpaRepository repository;

		@Autowired
    EntityManager entityManager;

    @BeforeEach
    void setup() {
        GoodsMetaMasterEntity masterEntity = GoodsMetaMasterEntity.builder()
                .metaName("브루노송테스트")
                .metaCode("BRUNO")
                .inputType("SELECT")
                .isGoods(UseYnEnum.Y)
                .mustSaveYn(UseYnEnum.Y)
                .useYn(UseYnEnum.N)
                .baseYn(UseYnEnum.N)
                .autoYn(UseYnEnum.N)
                .displayYn(UseYnEnum.N)
                .creId("user01")
                .creIp("192.168.0.1")
                .build();
        repository.save(masterEntity);
    }

    @Test
    @DisplayName("메타코드로 마스터 정보를 하나 가져온다") // 값이 같은 코드가 있다면 잘못 된 것이다.
    void findByMetaCodeTest() {

        String metaCode = "BRUNO";

        Optional<GoodsMetaMasterEntity> entity = repository.findByMetaCode(metaCode);
        GoodsMetaMasterEntity masterEntity = entity.get();

        assertThat(masterEntity.getMetaName()).isEqualTo("브루노송테스트");

    }
}
```

- 간단한 테스트를 진행합니다.
    - `ddl-auto: create-drop` 설정으로 테이블을 만들고 종료될 때 다시 삭제합니다. 어차피 메모리 DB라 테스트가 끝나면 없어집니다.
    - `@DataJpaTest`가 JPA만 테스트할 수 있게 해줍니다.
        - 기본적으로 내장 임베디드 데이터베이스를 씁니다.
        - application-test.yml의 spring.datasource는 주석 처리해도 무방합니다.
        - 원하는 DB를 쓰고 싶다면 `@AutoConfigureTestDatabase` 설정으로 내장 디비 사용을 제한할 수 있습니다.
        - 기본 내장 DB는 h2로 보입니다.

        ![[Jpa Repository TestCase 만들기.png]]

    - `@TestPropertySource`를 쓰지 않으면 test/resources/application.yml을 쓰는 것으로 알고 있습니다. 확인 필요합니다.
    - `EntityManager`도 정상적으로 동작합니다.

- @SpringBootTest를 쓰면 되는데 왜 이렇게 처리할까요?
    - 불필요한 객체까지 올릴 필요 없이 딱 단위 테스트만 할 수 있기 때문입니다.
    - Repository에만 집중해서 테스트 케이스를 만들 수 있습니다.
