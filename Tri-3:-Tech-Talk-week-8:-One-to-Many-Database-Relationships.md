# Build a One-to-Many Database Relationship
During Trimester 2 we discussed database relationship using Person and Scrum Team tables.  This example will show a One-to-Many relationship using Person and Roles tables.   Using a similar example in your project will help to support Login roles, which enables you to go beyond simple Login (Authentication) to Authorization; access to specific menus and content.  

* This lectures goes beyond CB, but is very consistent with enhancing understanding of Data Structures.
* There are many resources for One-to-Many relationship, however this one was found by Charlie Zhu and will assist with the final 3 Tech Talks given in class:  https://www.youtube.com/watch?v=VVn9OG9nfH0&t=6350s

### Objective 1: Review Setup of the Person [POJO](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/database/person/Person.java) and [JPA](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/database/person/PersonJpaRepository.java) file

```java
 @ManyToMany(fetch = EAGER)
    private Collection<Role> roles = new ArrayList<>();
```

### Objective 2: Introduce the Roles [POJO](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/database/role/Role.java) and [JPA](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/database/role/RoleJpaRepository.java) file

### Objective 3: Runner and Populating Test Data

Methods that we call to populate.