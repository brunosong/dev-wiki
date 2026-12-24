---
tags:
  - Domain-Driven-Design
  - JPA
library: "Pattern"
선택: "Yes"
---

# Domain Driven Design(DDD) 장점 예제1

## 1. 도메인 객체

DDD 패턴을 쓰면 도메인 객체를 만들어 씁니다. 회원이라는 도메인이 있다면 User라는 도메인 객체를 만들어 쓰는 식입니다. 그런데 왜 이렇게 쓰는지, 뭐가 좋아지는지 한동안 몰랐습니다. 마침 좋은 예제가 있어서 정리해 봤습니다.

> 도메인에 로직을 가져가면 서비스단이 단순해지고 테스트가 간편해지는지, 그 부분만 다룹니다. 예제는 가상입니다.

1.1 서비스

```java

@Slf4j
@Service
@RequiredArgsConstructor
public class PropertyService {
		
		private final GoodsMetaMasterJpaRepository masterJpaRepository;

    private final GoodsContsJpaRepository contsJpaRepository;
    
    private final GoodsContsMetaJpaRepository contsMetaJpaRepository;
    
    @Transactional
    public ResponseDto insertAndUpdateQstProperty( List<MetaBulkQstPropertyReqDto> reqDtoList ) {

        int sum = 0;

        final Long QUESTION_FILE_MASTER_SEQ = 79L;

        for (MetaBulkQstPropertyReqDto reqDto : reqDtoList) {

            // 1. 문항정보를 가져온다.
            GoodsContsEntity contsEntity = contsJpaRepository.findByGoodsSeqAndMasterSeq(reqDto.getGoodsSeq(), reqDto.getContentsSeq(), QUESTION_FILE_MASTER_SEQ )
                    .orElseThrow( () -> new MetabulkCustomApiException(reqDto.getGoodsSeq() + "의" + reqDto.getContentsSeq() + " 문항을 찾을 수 없습니다.") );

            // 2. 문항속성중에 코드가 같은 값을 찾는다
            GoodsContsMetaEntity goodsContsMetaEntity = contsEntity.getGoodsContsMetaEntityList().stream()
                    // 마스터코드와 파라미터로 들어온 코드가 같은게 있는지 조회한다
                    .filter(contsMeta -> contsMeta.getGoodsMetaMaster().getMetaCode().equals(reqDto.getQstMetaCode()))
                    // 마스터코드를 보고 문항용인지 커리큘럼용인지 확인한다 (is_goods=N && conts_gubun=Q)
                    .filter(contsMeta -> contsMeta.getGoodsMetaMaster().getIsGoods().equals(UseYnEnum.N))
                    .filter(contsMeta -> contsMeta.getGoodsMetaMaster().getContsGubun() != null && contsMeta.getGoodsMetaMaster().getContsGubun().equals("Q"))
                    .findFirst()
                    .orElseThrow(
                        () -> new MetabulkCustomApiException(reqDto.getQstMetaCode() + " 코드를 찾을 수 없습니다.")
                    );

            // 3. 업데이트 한다.
            GoodsMetaMasterEntity goodsMetaMaster = goodsContsMetaEntity.getGoodsMetaMaster();

            if( goodsMetaMaster.getInputType().equals("SELECT") || goodsMetaMaster.getInputType().equals("RADIO")) {
                // 3. ItemEntity를 가져온다.
                GoodsMetaItemEntity itemEntity = goodsMetaMaster.getMetaItemList().stream()
                        .filter(item -> item.getItemCode().equals(reqDto.getItemValue()))
                        .findFirst()
                        .orElseThrow(() -> new MetabulkCustomApiException(reqDto.getItemValue() + " 코드를 찾을 수 없습니다."));

                sum += contsJpaRepository.updateContsMetaItemSeq( goodsContsMetaEntity.getGcSeq(), goodsMetaMaster.getMasterSeq(),
                        itemEntity.getItemSeq());
                        
            } else if( goodsMetaMaster.getInputType().equals("TEXT") ) {
            
                sum += contsJpaRepository.updateContsMetaMetaValue( goodsContsMetaEntity.getGcSeq(), goodsMetaMaster.getMasterSeq(),
                        reqDto.getItemValue());
            }
        }

        if(reqDtoList.size() != sum) throw new MetabulkCustomApiException("업데이트 되지 않은 목록이 존재하여 롤백합니다.");

        return new ResponseDto(sum,true);

    }

}
```

1.2 GoodsMetaMasterEntity

```java
@Builder
@Getter
@NoArgsConstructor
@AllArgsConstructor
@Entity
@Table(name = "goods_meta_master")
public class GoodsMetaMasterEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "master_seq")
    private Long masterSeq;
    
    @Builder.Default
    @OneToMany(mappedBy = "metaMaster", fetch = FetchType.LAZY)
    private List<GoodsMetaItemEntity> metaItemList = new ArrayList<>();

    public void addGoodsMetaItemEntity(GoodsMetaItemEntity goodsMetaItemEntity){
        metaItemList.add(goodsMetaItemEntity);
    }
    
}
```

상당히 복잡합니다.

- 도메인 객체를 따로 분리하지 않고 JPA Entity 객체가 도메인 객체 역할까지 같이 하고 있습니다. 요즘 많이들 이렇게 씁니다. 이 부분 때문에 DDD가 조금 헷갈리기도 합니다.

1.3 테스트 케이스

이런 상황에서 테스트 케이스를 작성하려면 머리를 많이 써야 합니다.

---

## 2. 도메인 객체로 기능 이동

위에서 도메인 객체로 가져갈 수 있는 부분은 아래와 같습니다.

```java
// 3. ItemEntity를 가져온다.
GoodsMetaItemEntity itemEntity = goodsMetaMaster.getMetaItemList().stream()
        .filter(item -> item.getItemCode().equals(reqDto.getItemValue()))
        .findFirst()
        .orElseThrow(() -> new MetabulkCustomApiException(reqDto.getItemValue() + " 코드를 찾을 수 없습니다."));
```

주석을 친절하게 달아 두었습니다. 하지만 주석 없이도 어떤 일을 하는지 알아챌 수 있는 게 좋은 코드라고 생각합니다. 이 부분을 도메인 객체로 옮기고 알맞은 메소드 이름을 지어 보겠습니다.

2.1 GoodsMetaMasterEntity로 메소드 이동

```java
...
public class GoodsMetaMasterEntity {
	 ...
   public GoodsMetaItemEntity findGoodsMetaItemEntity(String itemValue){
        return this.getMetaItemList().stream()
                .filter(item -> item.getItemCode().equals(itemValue))
                .findFirst()
                .orElseThrow(() -> new MetabulkCustomApiException(itemValue + " 코드를 찾을 수 없습니다."));
   }
}
```

2.2 서비스 수정

```java
public ResponseDto insertAndUpdateQstProperty( List<MetaBulkQstPropertyReqDto> reqDtoList ) {
			  ...
		            //수정 된 부분
     GoodsMetaItemEntity itemEntity = 
								     goodsMetaMaster.findGoodsMetaItemEntity(reqDto.getItemValue());
				...								     

}
```

도메인 객체로 아이템을 찾는 기능을 옮기게 됨으로써 다른 서비스에서 GoodsMetaMasterEntity 에서 또 GoodsMetaItemEntity를 찾고 싶을 때 또 다시 저 기능을 만들지 않고 도메인에 내장된 기능을 쓰게 되면 일관성있는 기능을 제공할 수 있게 됩니다.

하나가 더 있습니다.

```java
// 2. 문항속성중에 코드가 같은 값을 찾는다
GoodsContsMetaEntity goodsContsMetaEntity = contsEntity.getGoodsContsMetaEntityList().stream()
        // 마스터코드와 파라미터로 들어온 코드가 같은게 있는지 조회한다
        .filter(contsMeta -> contsMeta.getGoodsMetaMaster().getMetaCode().equals(reqDto.getQstMetaCode()))
        // 마스터코드를 보고 문항용인지 커리큘럼용인지 확인한다 (is_goods=N && conts_gubun=Q)
        .filter(contsMeta -> contsMeta.getGoodsMetaMaster().getIsGoods().equals(UseYnEnum.N))
        .filter(contsMeta -> contsMeta.getGoodsMetaMaster().getContsGubun() != null && contsMeta.getGoodsMetaMaster().getContsGubun().equals("Q"))
        .findFirst()
        .orElseThrow(
            () -> new MetabulkCustomApiException(reqDto.getQstMetaCode() + " 코드를 찾을 수 없습니다.")
        );
```

이 부분은 좀더 복잡한 로직을 가지고 있습니다. 하지만 메소드로 만들게 되면 사용하는 파라미터는 한 개 뿐입니다.

2.3 GoodsContsEntity로 메소드 이동

```java
@SuperBuilder
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@AllArgsConstructor(access = AccessLevel.PROTECTED)
@Entity
@Table(name = "tb_goods_conts")
public class GoodsContsEntity extends DateBaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "gc_seq")
    private Long gcSeq;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "master_seq")
    private GoodsMetaMasterEntity goodsMetaMaster;

    @Builder.Default
    @OneToMany(mappedBy = "gcSeq", fetch = FetchType.LAZY)
    private List<GoodsContsMetaEntity> goodsContsMetaEntityList = new ArrayList<>();

    public void addGoodsContsMeta(GoodsContsMetaEntity goodsContsMetaEntity){
        goodsContsMetaEntityList.add(goodsContsMetaEntity);
    }

    public GoodsContsMetaEntity findGoodsContsMetaEntity(String qstMetaCode){
        return this.getGoodsContsMetaEntityList().stream()
                // 마스터코드와 파라미터로 들어온 코드가 같은게 있는지 조회한다
                .filter(contsMeta -> contsMeta.getGoodsMetaMaster().getMetaCode().equals(qstMetaCode))
                // 마스터코드를 보고 문항용인지 커리큘럼용인지 확인한다 (is_goods=N && conts_gubun=Q)
                .filter(contsMeta -> contsMeta.getGoodsMetaMaster().getIsGoods().equals(UseYnEnum.N))
                .filter(contsMeta -> contsMeta.getGoodsMetaMaster().getContsGubun() != null && contsMeta.getGoodsMetaMaster().getContsGubun().equals("Q"))
                .findFirst()
                .orElseThrow(
                        () -> new MetabulkCustomApiException(qstMetaCode + " 코드를 찾을 수 없습니다.")
                );
    }

}

```

2.4 서비스 수정

```java
@Transactional
public ResponseDto insertAndUpdateQstProperty( List<MetaBulkQstPropertyReqDto> reqDtoList ) {

        int sum = 0;

        final Long QUESTION_FILE_MASTER_SEQ = 79L;

        for (MetaBulkQstPropertyReqDto reqDto : reqDtoList) {

            // 1. 문항정보를 가져온다.
            GoodsContsEntity contsEntity = contsJpaRepository.findByGoodsSeqAndMasterSeq(reqDto.getGoodsSeq(), reqDto.getContentsSeq(), QUESTION_FILE_MASTER_SEQ )
                    .orElseThrow( () -> new MetabulkCustomApiException(reqDto.getGoodsSeq() + "의" + reqDto.getContentsSeq() + " 문항을 찾을 수 없습니다.") );

            // 2. 문항속성중에 코드가 같은 값을 찾는다
            GoodsContsMetaEntity goodsContsMetaEntity = 
						            contsEntity.findGoodsContsMetaEntity(reqDto.getQstMetaCode());
			}                    
}
```

위와 같이 한 줄로 서비스단이 확연히 줄어듭니다. 그리고 다른 서비스에서 쓸 때, 이 로직이 아주 복잡하다면 이렇게 만들어 둠으로써 간편하게 쓸 수 있다는 장점이 있습니다.

2.5 테스트 케이스

이제 서비스 테스트 케이스가 훨씬 수월해졌습니다. 처음 상황에서는 어떤 값이 나올지 미리 정해 두고 테스트해야 했지만, 이제는 도메인 자체를 테스트할 수 있습니다.

---

## 3. 도메인으로 더티체크 업데이트

이제 리포지토리를 보겠습니다. 아까부터 눈에 거슬렸을 부분입니다.

```java
public interface GoodsContsMetaJpaRepository extends JpaRepository<GoodsContsMetaEntity, Long> {

    @Modifying(clearAutomatically = true)
    @Query("update GoodsContsMetaEntity g set g.itemSeq = :itemSeq " +
            "where g.gcSeq = :gcSeq and g.goodsMetaMaster.masterSeq = :masterSeq")
    int updateContsMetaItemSeq(@Param("gcSeq") Long gcSeq, @Param("masterSeq") Long masterSeq, @Param("itemSeq") Long itemSeq);

    @Modifying(clearAutomatically = true)
    @Query("update GoodsContsMetaEntity g set g.metaValue = :metaValue " +
            "where g.gcSeq = :gcSeq and g.goodsMetaMaster.masterSeq = :masterSeq")
    int updateContsMetaMetaValue(@Param("gcSeq") Long gcSeq, @Param("masterSeq") Long masterSeq, @Param("metaValue") String metaValue);
}

```

예제는 아주 간단합니다. if문에 따라 `itemSeq`와 `metaValue`를 업데이트합니다.

3.1 문제의 업데이트 부분

```java
if( goodsMetaMaster.getInputType().equals("SELECT") || goodsMetaMaster.getInputType().equals("RADIO")) {
    GoodsMetaItemEntity itemEntity = 
								     goodsMetaMaster.findGoodsMetaItemEntity(reqDto.getItemValue());

    sum += contsJpaRepository.updateContsMetaItemSeq( goodsContsMetaEntity.getGcSeq(), goodsMetaMaster.getMasterSeq(),
            itemEntity.getItemSeq());
            
} else if( goodsMetaMaster.getInputType().equals("TEXT") ) {

    sum += contsJpaRepository.updateContsMetaMetaValue( goodsContsMetaEntity.getGcSeq(), goodsMetaMaster.getMasterSeq(),
            reqDto.getItemValue());
}
```

- 결국 GoodsContsMetaEntity를 업데이트해 주는 리포지토리입니다.

3.2 GoodsContsMetaEntity

```java
@SuperBuilder
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@AllArgsConstructor(access = AccessLevel.PROTECTED)
@Entity
@IdClass(GoodsContsId.class)
@Table(name = "tb_goods_conts_meta")
public class GoodsContsMetaEntity extends DateBaseEntity {

    @Id
    @Column(name = "gc_seq")
    private Long gcSeq;

    @Id
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "master_seq")
    private GoodsMetaMasterEntity goodsMetaMaster;

    @Enumerated(value = EnumType.STRING)
    private UseYnEnum useYn; //'사용여부'

    private Long itemSeq;

    private String metaValue;

}
```

예제에서는 이 부분을 업데이트하는 과정입니다. JPA 대신 Mybatis를 쓴다면 리포지토리를 만들어 동적쿼리를 생성해 쉽게 해결할 수 있습니다. jpa도 QueryDsl로 동적쿼리를 처리할 수 있지만, 이 예제에서는 DataJpa만으로 처리해 보겠습니다.

도메인 객체에 메소드를 만들고 JPA의 더티체킹으로 업데이트하는 방법을 써 보겠습니다.

3.3 도메인 객체에 업데이트 메소드 추가

```java
@Entity
public class GoodsContsMetaEntity extends DateBaseEntity {

    ...
    private Long itemSeq;

    private String metaValue;

    public void updateItemSeq(Long itemSeq) {
        this.itemSeq = itemSeq;
        this.metaValue = null;
    }

    public void updateMetaValue(String metaValue) {
        this.metaValue = metaValue;
        this.itemSeq = null;
    }

    public void updateGoodsMetaMaster(GoodsMetaMasterEntity goodsMetaMaster) {
        this.goodsMetaMaster = goodsMetaMaster;
    }

}
```

3.4 서비스 수정

```java
if( goodsMetaMaster.getInputType().equals("SELECT") || goodsMetaMaster.getInputType().equals("RADIO")) {
    GoodsMetaItemEntity itemEntity = 
								     goodsMetaMaster.findGoodsMetaItemEntity(reqDto.getItemValue());
    goodsContsMetaEntity.updateItemSeq(itemEntity.getItemSeq());
} else if( goodsMetaMaster.getInputType().equals("TEXT") ) {
 	  goodsContsMetaEntity.updateMetaValue(reqDto.getItemValue());
}

sum++;

```

한결 깔끔하고 목적이 분명해지며 Repository의 중복도 없앨 수 있습니다.

3.5 Repository 수정

```java

public interface GoodsContsMetaJpaRepository extends JpaRepository<GoodsContsMetaEntity, Long> {

}
```

---

## 4. 최종

```java
@Slf4j
@Service
@RequiredArgsConstructor
public class PropertyService {
		
		private final GoodsMetaMasterJpaRepository masterJpaRepository;

    private final GoodsContsJpaRepository contsJpaRepository;
    
    private final GoodsContsMetaJpaRepository contsMetaJpaRepository;
    
    @Transactional
    public ResponseDto insertAndUpdateQstProperty( List<MetaBulkQstPropertyReqDto> reqDtoList ) {

        int sum = 0;

        final Long QUESTION_FILE_MASTER_SEQ = 79L;

        for (MetaBulkQstPropertyReqDto reqDto : reqDtoList) {

            // 1. 문항정보를 가져온다.
            GoodsContsEntity contsEntity = contsJpaRepository.findByGoodsSeqAndMasterSeq(reqDto.getGoodsSeq(), reqDto.getContentsSeq(), QUESTION_FILE_MASTER_SEQ )
                    .orElseThrow( () -> new MetabulkCustomApiException(reqDto.getGoodsSeq() + "의" + reqDto.getContentsSeq() + " 문항을 찾을 수 없습니다.") );

            // 2. 문항속성중에 코드가 같은 값을 찾는다
            Optional<GoodsContsMetaEntity> optionalGoodsContsMetaEntity = contsEntity.findGoodsContsMetaEntity(reqDto.getQstMetaCode());

            // 3. 업데이트 한다.
            GoodsMetaMasterEntity goodsMetaMaster = goodsContsMetaEntity.getGoodsMetaMaster();

            if( goodsMetaMaster.getInputType().equals("SELECT") || goodsMetaMaster.getInputType().equals("RADIO")) {
            
                GoodsMetaItemEntity itemEntity = goodsMetaMaster.findGoodsMetaItemEntity(reqDto.getItemValue());
								goodsContsMetaEntity.updateItemSeq(itemEntity.getItemSeq());
								                        
            } else if( goodsMetaMaster.getInputType().equals("TEXT") ) {
		            goodsContsMetaEntity.updateMetaValue(reqDto.getItemValue());
            }
        }

        if(reqDtoList.size() != sum) throw new MetabulkCustomApiException("업데이트 되지 않은 목록이 존재하여 롤백합니다.");

        return new ResponseDto(sum,true);
   }
}
```

- 훨씬 코드가 간결해지고 보기에 좋아졌습니다.
- 테스트코드를 작성하기에 아주 수월해졌습니다.

여기까지 도메인 객체를 쓰는 이유를 봤습니다. 더 깊이 들어가는 헥사고날 아키텍처는 다음에 다시 다루겠습니다.
