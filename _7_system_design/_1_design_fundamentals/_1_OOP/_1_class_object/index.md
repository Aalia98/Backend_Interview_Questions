# What is object-oriented programming?

- Organizing a program around objects that have state (data) and behavior (operations). Start with a Task's fields and a method acting on it.

# What is a class? What is an object?

- A class is a blueprint that defines the data and behavior of objects. Object is an instance created from blueprint. Go has no class keyword. Use this only as a comparison, not as identical Go terminology.

# Task vs t1: what is the difference?

- Task is a type. t1 is a variable holding a value of that type. t2 is another variable/value.

# What are state and behavior in this example?

- State = ID, Title, Status. Behavior = an operation such as MarkDone. A type can have methods that express behavior.

# How do you create a struct value?

- t1 := Task{ID: 1, Title: "Learn OOP", Status: "todo"}. Named fields make the example easier to read.

# If t1.Status changes, does t2.Status change too?

- Not for our two separately created Task values. Each has its own fields.

# If t2 := t1 and then t2.Status changes, does t1 change?

- No for these int/string fields. Struct assignment copies the value. Later, if fields contain pointers, slices or maps, copies can still refer to shared underlying data. We will study that separately.

# Can Go define methods only on structs?

- No. A receiver base type must be a defined type in the same package, not a pointer or interface type. Methods can belong to other defined types too. You cannot add a method directly to a type defined in another package.

# Example for the method part of today's lesson (not a Task API feature request):

type Task struct {
    ID     int
    Title  string
    Status string
}

func (t *Task) MarkDone() {
    t.Status = "done"
}

// Inside main or another function:
t1 := Task{ID: 1, Title: "Learn OOP", Status: "todo"}
t2 := Task{ID: 2, Title: "Practice Go", Status: "todo"}
t1.MarkDone()
// t1.Status is "done"; t2.Status stays "todo".

# Explain this example without reading the code.

- Define the Task shape, create two values, call a method on the first, update only that task's status. Say what the pointer receiver does.

# Does MarkDone automatically save the change in MySQL?

- No. It only changes the Go value in memory. A database update needs a separate SQL operation. This example is about OOP basics, not persistence.

# Does merely adding a method give full encapsulation?

- No. These capitalized fields are exported, so other packages can still change them directly. Access control and validation need deliberate design; that is a later lesson.

# How would you test this behavior?

- Start both tasks as todo; call t1.MarkDone(); check t1 is done and t2 is still todo. For the zero-value case, check an uninitialized Status is empty. Formal Go test code comes in the testing lesson.

# Can you explain type vs value, create two tasks, predict which task changes, and explain why a mutating method uses a pointer receiver?

Mark each answer: A = without notes; B = needed a hint; C = not yet clear.
Stop when the session time ends. B/C answers go into the existing revision loop, not an extra study block.

### PRIMARY REFERENCES

- Go FAQ, OOP and type hierarchy: https://go.dev/doc/faq
- Go language specification, struct types / methods / values: https://go.dev/ref/spec
- Effective Go, methods and pointers vs values: https://go.dev/doc/effective_go

## ------------------------------------------------------------------------
OOP + SYSTEM DESIGN: INTERVIEW ANSWERS
Aalia | Lesson 1 | Updated 16 Nov 2026

CLASS / OBJECT IDEA, GO STRUCTS AND METHODS
Short answers to practise saying in your own words.
Method questions are included for this lesson; that part is still in progress.

1. What is object-oriented programming?
It is a way to keep related data and the actions on that data together. For example, a task has a title and status, and we can give it a method to mark it done.

2. What is a class? What is an object?
A class describes what an object will have and what it can do. An object is one instance of that class. Go does not have classes, so in Go I use types, structs and methods.

3. Does Go support OOP? Does it have classes?
Go supports OOP ideas, but not in the same way as Java. It has structs, methods and interfaces. It does not have classes or class inheritance.

4. What is a struct in Go?
A struct groups related fields. In my Task API, I used a Task struct to keep the task's ID, title and status together.

5. Task vs t1: what is the difference?
Task is the type. t1 is a variable holding one Task value. I can create another value, t2, using the same type.

6. Why group these fields instead of separate variables?
They all describe one task. Keeping them together makes it easier to pass a task around and return it as JSON. That is how I used Task in my API.

7. What are state and behaviour in this example?
The fields are the state, like the title and current status. A method is the behaviour, like MarkDone changing the status to done.

8. How do you create a struct value?
I can use a struct literal and give values to its fields:

t1 := Task{ID: 1, Title: "Learn OOP", Status: "todo"}

9. How do you read or change a field?
I use the dot. t1.Status reads the status, and t1.Status = "done" changes it.

10. What happens with var t Task and no explicit values?
Go gives each field its zero value. The ID is 0, and the title and status are empty strings. The status will not become todo by itself.

11. If t1.Status changes, does t2.Status change too?
No. In this example, they are two separate Task values. Changing the status of one does not change the other.

12. If t2 := t1 and then t2.Status changes, does t1 change?
No. That assignment copies the struct value. With our ID, title and status fields, changing t2 does not change t1. If a struct has a map, slice or pointer field, the copy can still share data through that field.

13. What is a method in Go?
A method is a function with a receiver. It is attached to a type. In our practice example, MarkDone is a method on *Task.

14. What is a receiver? What does t mean?
The receiver says which type the method belongs to. Here, t is the name I use to access that task inside the method. It is just a name, not a Go keyword.

15. Function vs method?
A function has no receiver. A method has one. For example, a function could take a task as an argument, but a method can be called as t1.MarkDone().

16. Why use *Task for a method that changes the task?
Because I want to change the original task. With *Task, t.Status = "done" updates it. With a Task value receiver, it would change only the method's copy.

17. When is a value receiver suitable?
When the method does not need to change the original value. For a small type, a method that only reads its fields can use a value receiver. I also check the other methods so the receiver choice stays consistent.

18. Can Go define methods only on structs?
No. I can also define methods on other types I declare in my package, like a named int type. I cannot add a method directly to a type from another package. The receiver's base type cannot itself be a pointer or interface type.

19. Explain this example without reading the code.
I create two Task values. Then I call MarkDone on t1. It changes t1's status to done, while t2 stays todo. The method uses a pointer receiver to change the original t1.

20. Does MarkDone automatically save the change in MySQL?
No. It only changes the task in memory. To save it in MySQL, I need to run an UPDATE query separately.

21. Does merely adding a method give full encapsulation?
No. These fields start with capital letters, so other packages can still access them. Adding a method does not stop someone from changing a field directly.

22. How would you test this behaviour?
I would create two tasks with status todo and call MarkDone on the first one. Then I would check that the first is done and the second is still todo.

PRACTICE EXAMPLE
This is a learning example, not a new feature in the Task API.

type Task struct {
    ID     int
    Title  string
    Status string
}

func (t *Task) MarkDone() {
    t.Status = "done"
}

// Inside main:
t1 := Task{ID: 1, Title: "Learn OOP", Status: "todo"}
t2 := Task{ID: 2, Title: "Practice Go", Status: "todo"}
t1.MarkDone()
fmt.Println(t1.Status, t2.Status) // done todo

REVISION
Say the answer first, then check it. Mark anything unclear for the next revision slot. No need to finish all 22 in one sitting.

SOURCES
https://go.dev/doc/faq
https://go.dev/ref/spec
https://go.dev/doc/effective_go

New lessons and their questions will be added to this same document.