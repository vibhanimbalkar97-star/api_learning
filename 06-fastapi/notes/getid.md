# **Part 3: GET by ID – Get one student**

Request:

```
GET /students/2
```

Code:

```
@app.get("/students/{student_id}", response_model=StudentResponse)def get_student(student_id: int, db: Session = Depends(get_db)):    student = db.query(Student).filter(        Student.id == student_id    ).first()    if student is None:        raise HTTPException(            status_code=404,            detail="Student not found"        )    return student
```

### **Line 1:&#x20;**`student_id: int`

```
student_id: int
```

URL mein jo ID aayegi, FastAPI usse integer ke roop mein validate karega.

Request:

```
/students/2
```

So:

```
student_id = 2
```

### **Line 2: Query**

```
student = db.query(Student).filter(    Student.id == student_id).first()
```

Let's break it:

- `db.query(Student)` – Student table se query.
- `.filter(Student.id == student_id)` – ID 2 wala record search.
- `.first()` – first matching record return.

Conceptually SQL query:

```
SELECT * FROM student_records
WHERE id = 2
LIMIT 1;
```

Ab `student` ke andar:

```
Student(    id=2,    name="Amit",    age=24,    course="React")
```

### **Line 3: Check student exists or not**

```
if student is None:
```

Agar ID 2 database mein nahi mili toh `.first()` `None` return karega.

Isliye 404 error:

```
raise HTTPException(    status_code=404,    detail="Student not found")
```

### **Line 4: Return**

```
return student
```

Pydantic ORM object ke attributes read karega aur JSON return karega.

```
{
    "id": 2,
    "name": "Amit",
    "age": 24,
    "course": "React"
}
```

# **Part 4: PUT method – Update all details**

Suppose existing record:

```
{
    "id": 1,
    "name": "Rahul",
    "age": 25,
    "course": "Python"
}
```

We want to change all details.

Request:

```
PUT /students/1
```

Body:

```
{
    "name": "Rahul Sharma",
    "age": 26,
    "course": "FastAPI"
}
```

Code:

```
@app.put("/students/{student_id}", response_model=StudentResponse)def update_student(    student_id: int,    student_data: StudentCreate,    db: Session = Depends(get_db)):    student = db.query(Student).filter(        Student.id == student_id    ).first()    if student is None:        raise HTTPException(status_code=404, detail="Student not found")    student.name = student_data.name    student.age = student_data.age    student.course = student_data.course    db.commit()    db.refresh(student)    return student
```

### **Step 1: What comes inside&#x20;**`student_data`**?**

Frontend sends:

```
{
    "name": "Rahul Sharma",
    "age": 26,
    "course": "FastAPI"
}
```

Pydantic validates it.

`student_data` becomes:

```
StudentCreate(    name="Rahul Sharma",    age=26,    course="FastAPI")
```

### **Step 2: Find existing student**

```
student = db.query(Student).filter(    Student.id == student_id).first()
```

Suppose ID 1 exists.

Now:

```
student.name    # Rahulstudent.age     # 25student.course  # Python
```

### **Step 3: Update values**

```
student.name = student_data.namestudent.age = student_data.agestudent.course = student_data.course
```

Let's see before and after:

| Attribute | Before | After        |
| --------- | ------ | ------------ |
| name      | Rahul  | Rahul Sharma |
| age       | 25     | 26           |
| course    | Python | FastAPI      |

Notice: We are assigning new values to the existing SQLAlchemy object.

### **Step 4: Save changes**

```
db.commit()db.refresh(student)
```

- `commit()` saves changes in PostgreSQL.
- `refresh()` reloads the updated values into the object.

### **Step 5: Return**

```
return student
```

Response:

```
{
    "id": 1,
    "name": "Rahul Sharma",
    "age": 26,
    "course": "FastAPI"
}
```

**Why don't we use&#x20;**`db.add(student)`**&#x20;here?**

Because this student was already retrieved through the session. SQLAlchemy is already tracking the object. We change its attributes and commit the changes.

# **Part 5: PATCH method – Update only selected fields**

Existing record:

```
{
    "id": 1,
    "name": "Rahul Sharma",
    "age": 26,
    "course": "FastAPI"
}
```

We only want to change the course.

Request:

```
PATCH /students/1
```

Body:

```
{
    "course": "GenAI"
}
```

Code:

```
@app.patch("/students/{student_id}", response_model=StudentResponse)def patch_student(    student_id: int,    student_data: StudentUpdate,    db: Session = Depends(get_db)):    student = db.query(Student).filter(        Student.id == student_id    ).first()    if student is None:        raise HTTPException(status_code=404, detail="Student not found")    update_data = student_data.model_dump(exclude_unset=True)    for key, value in update_data.items():        setattr(student, key, value)    db.commit()    db.refresh(student)    return student
```

### **Step 1: What comes inside&#x20;**`student_data`**?**

Frontend sends:

```
{
    "course": "GenAI"
}
```

Pydantic object:

```
StudentUpdate(    name=None,    age=None,    course="GenAI")
```

### **Step 2:&#x20;**`model_dump(exclude_unset=True)`

```
update_data = student_data.model_dump(exclude_unset=True)
```

Output:

```
{    "course": "GenAI"}
```

Why?

Because frontend sent only course. `exclude_unset=True` removes fields that were not supplied.

### **Step 3: Understand the&#x20;**`for`**&#x20;loop**

```
for key, value in update_data.items():    setattr(student, key, value)
```

Let's understand the dictionary:

```
update_data = {    "course": "GenAI"}
```

`update_data.items()` returns key-value pairs.

| key    | value |
| ------ | ----- |
| course | GenAI |

So loop executes:

```
key = "course"value = "GenAI"
```

Now:

```
setattr(student, key, value)
```

Is equivalent to:

```
student.course = "GenAI"
```

`setattr()` is a Python built-in function that sets an object's attribute dynamically.

Suppose frontend sends:

```
{
    "name": "Rahul N",
    "age": 27
}
```

Then dictionary becomes:

```
{    "name": "Rahul N",    "age": 27}
```

Loop executes twice:

```
student.name = "Rahul N"student.age = 27
```

Course remains unchanged.

### **Step 4: Commit and return**

```
db.commit()db.refresh(student)return student
```

Final response contains the updated complete student record.

**Why do we use a loop in PATCH but not PUT?**

- PUT: All fields are known and assigned directly.
- PATCH: The number of fields can change with every request, so a loop updates only the supplied fields.

# **Part 6: DELETE method – Delete student**

Suppose we want to delete student ID 2.

Request:

```
DELETE /students/2
```

Code:

```
@app.delete("/students/{student_id}")def delete_student(student_id: int, db: Session = Depends(get_db)):    student = db.query(Student).filter(        Student.id == student_id    ).first()    if student is None:        raise HTTPException(status_code=404, detail="Student not found")    db.delete(student)    db.commit()    return {"message": "Student deleted successfully"}
```

### **Step 1: Find student**

```
student = db.query(Student).filter(    Student.id == student_id).first()
```

Suppose ID 2 is found.

Then:

```
student = Student(    id=2,    name="Amit",    age=24,    course="React")
```

### **Step 2: Delete**

```
db.delete(student)
```

SQLAlchemy marks this object for deletion in the current session.

### **Step 3: Commit**

```
db.commit()
```

Now PostgreSQL applies the DELETE operation.

Conceptually:

```
DELETE FROM student_records
WHERE id = 2;
```

### **Step 4: Return message**

```
return {"message": "Student deleted successfully"}
```

Response:

```
{
    "message": "Student deleted successfully"
}
```

Notice: We don't need `db.refresh()` after deleting the record.

# **Part 7: Final comparison – What comes inside each variable?**

This table is important. Revise it before interviews.

| Method    | Variable       | What it contains                   |
| --------- | -------------- | ---------------------------------- |
| POST      | `student`      | Pydantic object                    |
| POST      | `student_data` | Dictionary                         |
| POST      | `new_student`  | SQLAlchemy object                  |
| GET all   | `students`     | List of SQLAlchemy objects         |
| GET by ID | `student`      | One SQLAlchemy object or None      |
| PUT       | `student_data` | Pydantic object                    |
| PUT       | `student`      | Existing SQLAlchemy object         |
| PATCH     | `student_data` | Pydantic object                    |
| PATCH     | `update_data`  | Dictionary of supplied fields      |
| DELETE    | `student`      | Existing SQLAlchemy object or None |

# **Part 8: Your practice – Predict the output**

Try these three questions. Don't execute the code first.

## **Check your understanding**

**1. POST: What will student_data contain after model_dump()?**

student = StudentCreate(name="Rahul", age=25, course="Python")\
student_data = student.model_dump()

A SQLAlchemy object

A dictionary

A JSON response



**2. What does Student(\*\*student_data) create?**

student_data = {"name": "Rahul", "age": 25, "course": "Python"}\
new_student = Student(\*\*student_data)

A SQLAlchemy Student object

A list

A database session



**3. PATCH: What will update_data contain?**

student_data = StudentUpdate(name=None, age=None, course="GenAI")\
update_data = student_data.model_dump(exclude_unset=True)

{"name": null, "age": null, "course": "GenAI"}

{"course": "GenAI"}

A SQLAlchemy object



Submit answers

**My suggestion:** Before moving to the next lesson, practise POST and PATCH by printing each variable:

```
print(student)print(type(student))print(student_data)print(type(student_data))print(new_student)print(type(new_student))
```

This will help you actually see the difference between Pydantic objects, dictionaries and SQLAlchemy objects in your VS Code terminal.

Next, we'll study SQLAlchemy filtering, searching, sorting and pagination.