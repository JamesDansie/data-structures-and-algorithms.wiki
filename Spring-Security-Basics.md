# Spring Security Basics
### Author: James Dansie
Steps to setup a spring authentication app;
1. Add stuff to add for spring from start.spring.io; devtools, web, spring security, thymeleaf, jpa, postgres.
2. application.properties - add the postgres url
```
spring.datasource.url=jdbc:postgresql://localhost:5432/albums
#comment out after making the database. It will rewrite every time
spring.jpa.hibernate.ddl-auto=update
#spring.datasource.url=jdbc:${DATABASE_URL}
```
3. By default you will be directed to the log in page.
4. Make a config package with a WebSecurityConfig class. Copy pasta from https://spring.io/guides/gs/securing-web/ under src/main/java/hello/WebSecurityConfig.java.
```Java
@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/", "/home").permitAll()
                .anyRequest().authenticated()
                .and()
            .formLogin()
                .loginPage("/login")
                .permitAll()
                .and()
            .logout()
                .permitAll();
    }

    @Bean
    @Override
    public UserDetailsService userDetailsService() {
        UserDetails user =
             User.withDefaultPasswordEncoder()
                .username("user")
                .password("password")
                .roles("USER")
                .build();

        return new InMemoryUserDetailsManager(user);
    }
}
```
.antMatchers("/", "/home").permitAll() lets people hit the home page, even if they're not logged in. Also you want to allow everyone (even not logged in users) to go to the log in page.

---

## References
* Example - https://spring.io/guides/gs/securing-web/#initial
* Details - https://spring.io/guides/topicals/spring-security-architecture/
* Cheat Sheet - https://github.com/codefellows/seattle-java-401d6/blob/master/SpringAuthCheatSheet.md