### SECURITY CONFIG BY BTBW

## Main Ideas:
- Differentiation between Admin and Student roles
- Admin role capabilities
- Back End Code examples
- Error Page pathway
- Reflection

BTBW has developed a security system that allows various users to sign in with roles. The two roles that are present right now are Admin and Student. The student role is able to delete users while the student role is not. 

## Example of Back End Code
```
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
This code is the specific piece in the backend that differentiates between the two roles. 

As seen above the DELETE api command is only given to the users with the role Admin, students only have the POST api command. For the DELETE command .antmatchers calls the method .hasAnyAuthority with the parameter "ROLE_ADMIN" This allows admins the access to delete users.

So what happens if a user Student role tries to delete another user without Authority? 
The website loads to an error page that is able to understand that an Unauthorized user used a command that they are not able to.

![image](https://user-images.githubusercontent.com/72889453/168649911-7b241eb2-5832-4589-808c-07d0abf296c9.png)






