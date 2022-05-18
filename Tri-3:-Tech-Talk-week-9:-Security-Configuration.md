# SECURITY CONFIG BY BTBW
BTBW group has assisted on the development of the Spring Security System, it allows users (Person POJO) to sign in with roles (Role POJO). Two role are present currently, ROLE_ADMIN and ROLE_ADMIN. In this implementation the ROLE_STUDENT is NOT able to delete users,  you must be ROLE_ADMIN to perform this task. 

## Main Ideas

Spring Security Code is focused in these areas: [Database Folder](https://github.com/nighthawkcoders/nighthawk_csa/tree/master/src/main/java/com/nighthawk/csa/mvc/database), [Security Folder](https://github.com/nighthawkcoders/nighthawk_csa/tree/master/src/main/java/com/nighthawk/csa/mvc/security), and [Navbar fragment](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/resources/templates/fragments/nav.html#L116-L126).

- Using Spring Security to Protect 
    - Defining POJOs
    - Authentication (LOGIN), requiring login to access certain parts of site
    - Authorization (ROLE), differentiation of permission between ROLE_ADMIN and ROLE_ADMIN
- Building Configuration and Overrides to support Spring Security
    - Back End Spring Security Overrides to use Person and Role POJOs
    - Front End Error Page for 403 authorization failure
    - Front End Page to Control Login/Logout buttons

## Edit
- Person- Defines the POJO
- Role- Assigns and stores each POJO id and name
- ModelInit- Enter every user and their roles into database even old users. Prevents retyping every user in database
- ModelRepo- Training and Overriding Spring Security to implement self database
- Security Config- explained below
- Model Config- spring login override

## Using Spring Security to Protect

## Back End Code - Defining Access
### [Link to Repo- Security](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/security/SecurityConfig.java)


As seen above the DELETE api command is only given to the users with the role Admin, students only have the POST api command. For the DELETE command .antmatchers calls the method .hasAnyAuthority with the parameter "ROLE_ADMIN" This allows admins the access to delete users.

So what happens if a user Student role tries to delete another user without Authority? 
The website loads to an error page that is able to understand that an Unauthorized user used a command that they are not able to.

``` java
protected void configure(HttpSecurity http) throws Exception { //THis is going to be altered to use the JWT
        // security rules
        http
            .authorizeRequests()
                .antMatchers(POST, "/api/person/post/**").hasAnyAuthority("ROLE_STUDENT")
                .antMatchers(DELETE, "/api/person/delete/**").hasAnyAuthority("ROLE_ADMIN")
                .antMatchers("/database/personupdate/**").hasAnyAuthority("ROLE_STUDENT")
                .antMatchers("/database/persondelete/**").hasAnyAuthority("ROLE_ADMIN")
                .antMatchers( "/api/person/**").permitAll()
                .antMatchers( "/api/refresh/token/**").permitAll()
                .antMatchers("/", "/starters/**", "/frontend/**", "/mvc/**", "/database/person/**", "/database/personcreate", "/database/scrum/**", "/course/**").permitAll()
                .anyRequest().authenticated()
                .and()
            .formLogin()
                .loginPage("/login")
                .permitAll()
                .and()
            .logout()
                .logoutRequestMatcher(new AntPathRequestMatcher("/logout"))
                .logoutSuccessUrl("/database/person")
                .permitAll()
        ;
        // Cross-Site Request Forgery needs to be disabled to allow activation of JS Fetch URIs
        http.csrf().disable();
    }
```
## Backend Code - Training Spring Security to use POJO Person and Roles
### [Link to ModelRepo](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/database/ModelRepository.java)

```java
/* UserDetailsService Overrides and maps Person & Roles POJO into Spring Security */
    @Override
    public org.springframework.security.core.userdetails.UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        Person person = personJpaRepository.findByEmail(email); // setting variable user equal to the method finding the username in the database
        if(person==null){
            throw new UsernameNotFoundException("User not found in database");
        }
        Collection<SimpleGrantedAuthority> authorities = new ArrayList<>();
        person.getRoles().forEach(role -> { //loop through roles
            authorities.add(new SimpleGrantedAuthority(role.getName())); //create a SimpleGrantedAuthority by passed in role, adding it all to the authorities list, list of roles gets past in for spring security
        });
        return new org.springframework.security.core.userdetails.User(person.getEmail(), person.getPassword(), authorities);
    }
```





