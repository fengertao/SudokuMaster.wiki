#### Service Todo

1.  https://www.baeldung.com/spring-boot-testing ; @WebMvcTest vs @SpringBootTest; @TestConfiguration; @DataJpaTest
1.  http://www.springboottutorial.com/spring-boot-auto-configuration; https://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-auto-configuration.html
1.  https://docs.spring.io/spring-boot/docs/current/reference/html/howto-database-initialization.html
1.  ds.setUrl("jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1;MODE=Oracle;TRACE_LEVEL_SYSTEM_OUT=2;INIT=CREATE SCHEMA IF NOT EXISTS xxx\\;SET SCHEMA xxx");
1.  Create test suite, move liquebase and application initial into test suite
1.  Multi active profile, for mysql and H2base
1.  Group Authorize
1.  @NotEmpty VS notnull = true
1.  @Cacheable
1.  Move list of dev tools url into application.properties
1.  Multi authority and hierachy authority
1.  Dynamic SQL table name
1.  Table Column size and type
1.  encrypt password in properties file
1.  No StrackTrack in error page
1.  Set @email validation error to page
1.  Spring security unit test
1.  user unit test
1.  rest test login with charlie
1.  Support both stateless REST and httpsession
1.  More Sudoku Method implementation
1.  decouple Encrypt Algorithe
1.  Remove password from return user list
1.  Service injected by Autowire
1.  User can query self, admin can query all user
1.  @CrossOrigin remove hard code IP and port
1.  Add username into error msg
1.  Spring AOP
1.  AspectJ
1.  Use Spring EL
1.  HasRole VS hasAuthority VS HasPermission
    - hasAnyRole([role1,role2])
    - hasAnyAuthority([authority1,authority2])
    - hasPermission(Object target, Object permission)
    - hasPermission(Object targetId, String targetType, Object permission)
1.  hasPermission
    To use hasPermission() expressions, you have to explicitly configure a PermissionEvaluator in your application context. This would look something like this:

    ```xml
    <security:global-method-security pre-post-annotations="enabled">
        <security:expression-handler ref="expressionHandler"/>
    </security:global-method-security>
    <bean id="expressionHandler" class="org.springframework.security.access.expression.method.DefaultMethodSecurityExpressionHandler">
        <property name="permissionEvaluator" ref="myPermissionEvaluator"/>
    </bean>
    ```
1.  Principal VS Authentication
1.  Referring to Beans in Web Security Expressions

    ```java
    public class WebSecurity {
         public boolean check(Authentication authentication, HttpServletRequest request) {
                 ...
         }
    }
    http
         .authorizeRequests()
                 .antMatchers("/user/**").access("@webSecurity.check(authentication,request)")
                 ...

    public class WebSecurity {
            public boolean checkUserId(Authentication authentication, int id) {
                    ...
            }
    }
    http
        .authorizeRequests(authorizeRequests ->
            authorizeRequests
                .antMatchers("/user/{userId}/**").access("@webSecurity.checkUserId(authentication,#userId)")
                ...
        );
    ```

1.  Path variable in rest
1.  LDAP integration

    ```java
    @Test
    public void ldapAuthenticationIsSuccessful() throws Exception {
            Hashtable<String,String> env = new Hashtable<String,String>();
            env.put(Context.SECURITY_AUTHENTICATION, "simple");
            env.put(Context.SECURITY_PRINCIPAL, "cn=joe,ou=users,dc=mycompany,dc=com");
            env.put(Context.PROVIDER_URL, "ldap://mycompany.com:389/dc=mycompany,dc=com");
            env.put(Context.SECURITY_CREDENTIALS, "joespassword");
            env.put(Context.INITIAL_CONTEXT_FACTORY, "com.sun.jndi.ldap.LdapCtxFactory");

            InitialLdapContext ctx = new InitialLdapContext(env, null);

    }
    ```

1.  SSO integration
1.  Spring Data integration
1.  Reactive support
1.  PreAuthorize
    ```java
    @PreAuthorize("#contact.name == authentication.name")
    public void doSomething(Contact contact);
    ```
1.  @PreFilter and @PostFilter
    ```java
    @PreAuthorize("hasRole('USER')")
    @PostFilter("hasPermission(filterObject, 'read') or hasPermission(filterObject, 'admin')")
    public List<Contact> getAll();
    ```
1.  ACL
1.  Meta Annotaion
    ```java
    @PreAuthorize("#contact.name == authentication.name")
    //Change into
    @Retention(RetentionPolicy.RUNTIME)
    @PreAuthorize("#contact.name == authentication.name")
    public @interface ContactPermission {}
    ```
1.  pagination in user list
    ```java
    @Repository
    public interface MessageRepository extends PagingAndSortingRepository<Message,Long> {
        @Query("select m from Message m where m.to.id = ?#{ principal?.id }")
        Page<Message> findInbox(Pageable pageable);
    }
    ```
1.  Save user grid
1.  update/delete user grid (with ACL)
1.  Deploy code into Azure or EC2
1.  HttpSecurity VS Web Security
    ```java
    protected configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests(authorizeRequests ->
                authorizeRequests
                    .mvcMatchers("/admin").hasRole("ADMIN")
            );
    }
    ```
1.  Spring MVC
1.  Spring EL
1.  Enable SSL
1.  Converage test
1.  integrate with Amazon Lambda
1.  coroutine in java

#### UI todo

1. Generator
1. <React.StrictMode/>
1. Loading indicator, https://reactjs.org/docs/testing-recipes.html useEffert,useState
1. Remove duplication from css
1. Approve applicant
1. user wrong email error message (depends on server side)
1. Remove hard coded IP port
1. Align layout to center
1. Input field validation https://jaredpalmer.com/formik/
1. Redux repo
1. Safe logout
1. webpack
1. uuid
1. check bind
1. componentDidMount
1. what is 'use strict'
1. container and representation module
1. flux
1. react bootstrap
   ```bash
   npm install react-bootstrap --save
   npm install bootstrap@3 --save
   import 'bootstrap/dist/css/bootstrap.css';
   import 'bootstrap/dist/css/bootstrap-theme.css';
   import { Navbar, Jumbotron, Button } from 'react-bootstrap';
   ```
1. Jest testing
1. Jest SNAPSHOT testing
1. Storebook
   ```
    First, install the following npm package globally:
    npm install -g getstorybook
    Then, run the following command inside your app’s directory:
    getstorybook
    After that, follow the instructions on the screen.
    Learn more about React Storybook:
    Screencast: Getting Started with React Storybook
    GitHub Repo
    Documentation
    Snapshot Testing with React Storybook
   ```
1. Progressive Web App

   You can turn your React app into a [Progressive Web App](https://developers.google.com/web/progressive-web-apps/) by following the steps in [this repository](https://github.com/jeffposnick/create-react-pwa).

1. firebase 下·
1. github pages
1. sublime text & Prettier
1. intellij & Prettier (for markdown etc)
