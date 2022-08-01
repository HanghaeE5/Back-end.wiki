### 문제 발생
- 1번의 쿼리를 날렸을 때 의도하지 않은 N번의 쿼리가 추가적으로 실행되는 문제 발생
### 발생 원인
#### 예시 Entity 객체
        
```
@Entity
public class Post {
    @Id
    private Long id;

    @OneToMany(mappedBy = "post", fetch = FetchType.EAGER)// 즉시로딩
    //@OneToMany(mappedBy = "post", fetch = FetchType.LAZY)// 지연로딩
    private List<Comment> commentList;
}
```

```       
@Entity
public class Comment {
    @Id
    private Long id;

    @ManyToOne
    private Post post;
}
```
        
#### 즉시 로딩인 경우
- 즉시 로딩의 경우 `PostRepository.findById(id)` 를 통해 Post 를 조회하면 Post 와 Comment 를 두번의 SQL 로 조회하는 것이 아닌 join 을 사용하여 한번의 SQL 로 조회한다.
- 하지만 JPQL `@Query(select p from Post p)` 사용 시 N+1 문제가 발생한다. Post 가 조회되면서 즉시로딩이므로 Comment 가 새로운 Sql 문으로 조회된다. 조회된 Post 의 개수만큼 Sql 문이 실행된다.

#### 지연 로딩인 경우
- 지연 로딩이므로 Post 를 조회할 때 N+1 문제가 발생하지는 않는다.
- 하지만 조회한 Post 를 이용해 `post.getComment().size()` 를 실행하면 comment 를 조회하기 위한 Sql 이 실행되며 N+1 문제가 발생한다.

### 해결방안
#### Fetch Join
- 가장 일반적인 방법이며 SQL 조인을 사용하여 연관된 엔티티를 함께 조회하여 해결하는 방법이다.
- `@Query("select p from Post p join fetch p.comment")`
- 단점으로는 1:N 조인을 했기 때문에 중복된 결과가 나타날 수 있다. JPQL DISTINCT 를 사용하여 중복을 제거할 수 있다.
- 하나의 쿼리문으로 가져오다 보니 페이징 단위로 데이터를 가져오는것이 불가능하다.

#### hibernate Batchsize
        
```
@org.hibernate.annotations.BatchSize(size = 10)
@OneToMany(mappedBy = "post")
private List<Comment> commentList;
```

- 연관관계에 있는 엔티티 조회 시 size 만큼 Sql IN 절을 사용하여 조회한다.
        
```sql
SELECT * FROM COMMENT WHERE POST_ID IN (
?, ?, ?, ?, ?, ?, ?, ?, ?, ? // size 10
)
```
        
#### hibernate Fetch
        
```
@org.hibernate.annotations.Fetch(FetchMode.SUBSELECT)
@OneToMany(mappedBy = "post")
private List<Comment> commentList;
```
        
- 하나의 sql 문 안에 포함되는 또다른 select sql 문을 사용
        
```java
SELECT C FROM COMMENT C WHERE C.POST_ID IN (
         SELECT C.ID FROM COMMENT C
)
```
        
### 결론
- 즉시 로딩은 사용하지 않고 지연로딩 사용하는 것이 좋다. 즉시 로딩의 경우 필요하지 않은 데이터까지 함께 로딩하게 되는 상황이 많아진다.
- 지연 로딩을 기본으로 사용하며, 필요한 경우에 페치조인, 하이버네이트 배치 사이즈, 페치 등을 사용하여 성능 최적화를 한다.