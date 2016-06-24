* H2로 spring.jpa.hibernate.ddl-auto=create 옵션을 주면 자동으로 테이블을 생성해주는데, 자꾸 아래와 같은 에러가 남

```
 "; expected "identifier"; spring boot
```

* 원인은 offset때문이었다. 예약어 이슈 인듯한데, h2 console에서 실행을 해보면 아무런 문제가 없어서 디버깅 하기 어려웠는데, 혹시나 해서 아래와 같은 식으로 설정하니 잘 동작함. 

```
    @Column(name = "[name]")
    private String name;
    @Column(name = "[offset]")
    private int offset;
```