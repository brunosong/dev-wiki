---
tags:
  - JPA
---

# DataAccessLayer Module에서 @DataJpaTest 사용하기

DataAccess Layer에서 `@DataJpaTest` 어노테이션으로 테스트하는 방법을 정리했습니다.

---

## 1. 준비

### 1.1 pom.xml

```xml
<dependencies>
  <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-jpa</artifactId>
  </dependency>
  <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-test</artifactId>
      <scope>test</scope>
  </dependency>
  <dependency>
      <groupId>com.brunosong.transfer.system</groupId>
      <artifactId>transfer-application-service</artifactId>
  </dependency>
  <dependency>
      <groupId>com.h2database</groupId>
      <artifactId>h2</artifactId>
  </dependency>
</dependencies>
```

DataAccess 관련 라이브러리만 추가합니다. h2는 test와 샘플 소스에서 직접 쓰기 때문에 scope를 지정하지 않았습니다.

### 1.2 패키지 구조

```
    ├─transfer-dataaccess
    │  ├─src
    │  │  ├─main
    │  │  │  ├─java
    │  │  │  │  └─com
    │  │  │  │      └─brunosong
    │  │  │  │          └─transfer
    │  │  │  │              └─system
    │  │  │  │                  └─transfer
    │  │  │  │                      └─dataaccess
    │  │  │  │                          ├─chapter
    │  │  │  │                          │  ├─adapter
    │  │  │  │                          │  ├─entity
    │  │  │  │                          │  ├─mapper
    │  │  │  │                          │  └─repository
    │  │  │  │                          └─course
    │  │  │  │                              ├─adapter
    │  │  │  │                              ├─entity
    │  │  │  │                              ├─mapper
    │  │  │  │                              └─repository
    │  │  │  └─resources

```

DataAccess Module에는 main()과 @SpringBootApplication이 없습니다.

### 1.3 Test Target

Adapter Class

```java
@Component
public class ChapterRepositoryImpl implements ChapterRepository {

    private final ChapterJpaRepository chapterJpaRepository;
    private final ChapterDataAccessMapper dataAccessMapper;

    public ChapterRepositoryImpl(ChapterJpaRepository chapterJpaRepository,
                                 ChapterDataAccessMapper dataAccessMapper) {
        this.chapterJpaRepository = chapterJpaRepository;
        this.dataAccessMapper = dataAccessMapper;
    }

    @Override
    public List<Chapter> findByUpSeq(Long upSeq) {
        return chapterJpaRepository.findAll().stream().map(dataAccessMapper::chapterEntityToChapter)
                .collect(Collectors.toList());
    }
}
```

Jpa Repository

```java
@Repository
public interface ChapterJpaRepository extends JpaRepository<ChapterEntity,Long> {
    List<ChapterEntity> findByCourseCourseSeq(CourseEntity course);
}

@Repository
public interface CourseJpaRepository extends JpaRepository<CourseEntity,Long> {
    ChapterEntity findByCourseSeq(Long courseSeq);
}
```

Entitys

```java
@Getter
@Entity
@Table(name = "main_course")
@Builder
@AllArgsConstructor
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class CourseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "course_seq")
    private Long courseSeq;

    @Column(name = "course_name")
    private String courseName;

    @Builder.Default
    @OneToMany(mappedBy = "course", cascade = CascadeType.ALL)
    @OrderBy("chapOrder ASC")
    private List<ChapterEntity> chapterList = new ArrayList<>();

    public void addChapter(ChapterEntity chapterEntity) {
        chapterEntity.setCourse(this);
        chapterList.add(chapterEntity);
        chapterEntity.setChapOrder(chapterList.size());
    }
}

@Getter
@Entity
@Table(name = "main_chap")
@Builder
@AllArgsConstructor
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class ChapterEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "chap_seq")
    private Long chapSeq;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "courseSeq")
    private CourseEntity course;

    @Column(name = "chap_title")
    private String chapTitle;

    @Column(name = "chap_type")
    @Enumerated(value = EnumType.STRING)
    private ChapterTypeEnum chapType;

    @Column(name = "chap_order")
    private int chapOrder;

    public void setCourse(CourseEntity course) {
        this.course = course;
    }

    public void setChapOrder(int chapOrder) {
        this.chapOrder = chapOrder;
    }

    public enum ChapterTypeEnum {
        KOR,
        ENG,
        MATH
    }

}
```

JPA가 정상 동작하는지 테스트해야 한다는 사람과 하지 않아도 된다는 사람이 있습니다. 저는 Entity 사이의 관계 등을 설정할 때 정상 동작하는지는 테스트해야 한다고 생각합니다.

그래서 JPA Repository를 테스트하면서 관계 설정이 잘 되어 있는지 저장 테스트를 하고, 쿼리가 정상적으로 나가 원하는 데이터를 가져오는지 테스트하고, Adapter Class도 정상 동작하는지 통합테스트를 만들겠습니다.

---

## 2. Test

### 2.1 설정

먼저 테스트 클래스를 만들고 `@DataJpaTest`를 붙여 보겠습니다.

```java
@DataJpaTest
class ChapterJpaRepositoryTest {...}
```

그러면 아래와 같은 오류가 납니다.

![[DataAccessLayer Module에서 @DataJpaTest 사용하기 01.png]]

Unable to find a @SpringBootConfiguration, you need to use @ContextConfiguration or @SpringBootTest(classes=...) with your test

내용은 간단합니다. @SpringBootConfiguration 어노테이션이 필요하니 테스트 코드에서 `@ContextConfiguration`이나 `@SpringBootTest(classes=...)`로 임포트하라는 뜻입니다.

 TestConfiguration 클래스를 만들고 임포트하겠습니다.

```java
@SpringBootConfiguration
public class DataAccessTestConfiguration {}
```

```java
@ContextConfiguration(classes = DataAccessTestConfiguration.class)
@DataJpaTest
class ChapterJpaRepositoryTest {...}
```

다시 기동하면 이번에는 다른 에러가 납니다.

```java
java.lang.IllegalStateException: Unable to retrieve @EnableAutoConfiguration base packages
at org.springframework.boot.autoconfigure.AutoConfigurationPackages.get(AutoConfigurationPackages.java:78) ~[spring-boot-autoconfigure-2.7.12.jar:2.7.12]
```

이 상황만 놓고 보면 스프링 부트 자동설정은 올라온 것을 확인할 수 있습니다. 지금 에러는 JPA에 Base를 지정하라는 내용입니다. JPA 설정을 지정하겠습니다.

```java
@EnableJpaRepositories(basePackages = { "com.brunosong.transfer.system.transfer.dataaccess"})
@EntityScan(basePackages = { "com.brunosong.transfer.system.transfer.dataaccess" })
@SpringBootConfiguration
public class DataAccessTestConfiguration {}
```

다시 기동해 보면 `@DataJpaTest`가 정상 동작합니다.

![[DataAccessLayer Module에서 @DataJpaTest 사용하기 02.png]]

내장 H2 DB를 써서 테이블도 자동으로 생성되었습니다.

### 2.2 JpaRepository 통합 Test

```java
@ContextConfiguration(classes = DataAccessTestConfiguration.class)
@DataJpaTest
class CourseJpaRepositoryTest {

    @Autowired
    CourseJpaRepository courseJpaRepository;

    @Test
    void SAVE_테스트() {
        CourseEntity course = CourseEntity.builder()
                .courseName("테스트 코스")
                .build();

        ChapterEntity chapter1 = ChapterEntity.builder()
                .course(course)
                .chapTitle("테스트 코스 챕터 1")
                .build();

        course.addChapter(chapter1);

        CourseEntity save = courseJpaRepository.save(course);

        Assertions.assertThat(save.getCourseSeq()).isNotNull();
        Assertions.assertThat(save.getChapterList().get(0).getChapSeq()).isNotNull();
    }
}
```

JPA 관계가 정상 동작하는지 확인하는 테스트를 작성했습니다. 테이블 관계 로그와 저장 로그를 보겠습니다.

```java
Hibernate: create table main_chap (chap_seq bigint generated by default as identity, chap_title varchar(255), chap_type varchar(255), course_seq bigint, primary key (chap_seq))
Hibernate: create table main_course (course_seq bigint generated by default as identity, course_name varchar(255), primary key (course_seq))
Hibernate: alter table main_chap add constraint FK2ggpnpn6envetg6bhx8bxoeg2 foreign key (course_seq) references main_course
...
Hibernate: insert into main_course (course_seq, course_name) values (default, ?)
Hibernate: insert into main_chap (chap_seq, chap_title, chap_type, course_seq) values (default, ?, ?, ?)
```

`@OneToMany`, `@ManyToOne`, `cascade = CascadeType.ALL` 기능이 정상 동작했습니다.

### 2.3 RepositoryImpl(Adapter) 통합 Test

이 Adapter 테스트는 앞의 것과 조금 다르게 설정해야 합니다.

```java
@ContextConfiguration(classes = {DataAccessTestConfiguration.class,
                                 ChapterRepositoryImpl.class,
                                 ChapterDataAccessMapper.class})
@DataJpaTest
class ChapterRepositoryImplTest {...}
```

위와 같이 필요한 클래스를 import해야 합니다. `@DataJpaTest`가 `@Component` 어노테이션을 읽어 들이지 않기 때문입니다. `@SpringBootApplication(scanBasePackages)`으로 지정하면 읽어 들일 것 같지만, `@DataJpaTest` 때문에 오버라이드되는지 `@Component`를 읽지 못합니다.

```java

@TestInstance(TestInstance.Lifecycle.PER_CLASS)
@ContextConfiguration(classes = {DataAccessTestConfiguration.class,
        ChapterRepositoryImpl.class,
        ChapterDataAccessMapper.class})
@DataJpaTest
class ChapterRepositoryImplTest {

    @Autowired
    EntityManager entityManager;

    @Autowired
    ChapterRepository chapterRepository;

    @Autowired
    CourseJpaRepository courseJpaRepository;

    public Long courseSeq;

    @BeforeAll
    public void setup() {
        CourseEntity course = CourseEntity.builder()
                .courseName("테스트 코스")
                .build();

        ChapterEntity chapter1 = ChapterEntity.builder()
                .course(course)
                .chapTitle("테스트 코스 챕터 1")
                .build();
        ChapterEntity chapter2 = ChapterEntity.builder()
                .course(course)
                .chapTitle("테스트 코스 챕터 2")
                .build();
        course.addChapter(chapter1);
        course.addChapter(chapter2);

        CourseEntity save = courseJpaRepository.save(course);
        courseSeq = save.getCourseSeq();

    }

    @Test
    void 정상적으로_CHATER_LIST를_가져온다() {

        List<Chapter> chapterList = chapterRepository.findByCourseSeq(courseSeq);
        Assertions.assertThat(chapterList).hasSize(2);

        // @Order Check
        Assertions.assertThat(chapterList.get(0).getChapOrder()).isEqualTo(1);
        Assertions.assertThat(chapterList.get(1).getChapOrder()).isEqualTo(2);
        Assertions.assertThat(chapterList.get(0).getChapTitle()).isEqualTo("테스트 코스 챕터 1");
        Assertions.assertThat(chapterList.get(1).getChapTitle()).isEqualTo("테스트 코스 챕터 2");

        Assertions.assertThat(chapterList.get(0).getChapSeq()).isNotNull();
        Assertions.assertThat(chapterList.get(1).getChapSeq()).isNotNull();

    }
}
```

이렇게 하면 Order가 정상 동작했는지, 시퀀스가 생성되었는지 확인할 수 있습니다.

![[DataAccessLayer Module에서 @DataJpaTest 사용하기 03.png]]

커버리지를 돌려 보면 어느 정도 커버되는 것을 확인할 수 있습니다.
