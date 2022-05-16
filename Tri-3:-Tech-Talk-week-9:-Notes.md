# Build a Many-to-One Database Relationship
Continuing with persistent data for a user, this tech talk is focused on building a relational table for User notes. 

* Goals form this Tech Talk
    * Make POJO for Notes table in your database
    * Build the Many-to-One relationship
    * Build JPA
    * Establish Controller methods
    * Build Frontend with Thymeleaf

### POJO

### Many-to-One relationships

### JPA

### Controller

### Frontend Form
The Form is used for new Post/Blog.  Here are key elements...
* The form is bound using bound to the note object (see th:object="${note}"). 
* It is critical to have th:field="*{person.id}" hidden reference.  This will link Note to Person in backend save.
* The textarea is used for input to be more Note like.

```html
   <form class="form-inline" action="#" th:action="@{/database/notes}" th:object="${note}" method="POST">
        <table class="table">
          <thead>
          <tr>
            <!-- avoid warnings on binding person.id line -->
            <label for="id" hidden>ID</label>
          </tr>
          <tr>
            <th><label for="text">Create a new note:</label></th>
          </tr>
          </thead>
          <tbody>
            <tr>
              <!-- everything fails without binding person.id -->
              <input type="number" th:field="*{person.id}" id="id" hidden class="form-control-plaintext" >
            </tr>
            <tr>
              <td><textarea rows = "5" cols = "100%" th:field="*{text}" id="text" required></textarea></td>
            <td><input type="submit" value="Add" ></td>
          </tr>
          </tbody>
        </table>
      </form>
```

### Frontend Display
A table is used to display history of Post/Blog.  Here are key elements...
* The "notes" is received as a data source that is specific to the logged in User
* Uses th:each to process each element in list
* UI preference is these are in reverse order and array is used to process them backwards (choice is to handle this in frontend but it could be handled in JPA query as well.
* Very import "th:utext" is used to make sure it is rendered HTML versus text-based HTML

```html
    <div class="table-responsive">
        <table class="table">
          <tbody>
            <!--Notes output area, Jinja lines iterate through notes,
                note.text is html converted from markdown requires th:utext
            -->
            <tr th:each="i : ${#numbers.sequence(notes.size() - 1, 0, -1)}"
                th:with="n=${notes[i]}">
              <td><span th:utext="${n.text}"></span></td>
            </tr>
          </tbody>
        </table>
      </div>
```