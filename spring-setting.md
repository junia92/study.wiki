## 시작
1. Spring Lagacy project
2. 아무 이름을 주고 spring MVC Project
3. 경로 주기
4. Finish

***

## 한글화
* 해당 spring의 web.xml에 복붙
```
   <!-- 추가 시작 -->
   <filter>
      <filter-name>encodingFilter</filter-name>
      <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
      <init-param>
         <param-name>encoding</param-name>
         <param-value>UTF-8</param-value>
      </init-param>
      <init-param>
         <param-name>forceEncoding</param-name>
         <param-value>true</param-value>
      </init-param>
   </filter>
   <filter-mapping>
      <filter-name>encodingFilter</filter-name>
      <url-pattern>*.mg</url-pattern>
   </filter-mapping>
   <!-- 추가 끝 -->
```

***

