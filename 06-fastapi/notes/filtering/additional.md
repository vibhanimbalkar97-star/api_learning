We'll cover the remaining 3 topics one by one using your existing `Student` model (`name`, `age`, `course`).

# **Lesson 7.3 – Range filtering using&#x20;**`.between()`

### **1. What is it?**

Range filtering means finding records whose values fall between two values.

Example: Find students whose age is between 20 and 30.

### **2. Why and where do we use it?**

In real applications:

- Find students aged between 20 and 30.
- Find products within a price range.
- Find employees with salaries within a range.

If we don't use range filtering, we may need to write two separate conditions.

### **3. How to implement it?**

```python
@app.get("/students/age-range", response_model=list[StudentResponse])
def filter_age(min_age: int, max_age: int, db: Session = Depends(get_db)):

    students = db.query(Student).filter(
        Student.age.between(min_age, max_age)
    ).all()

    return students
```

### **4. What does frontend send?**

```plaintext
GET /students/age-range?min_age=20&max_age=30
```

FastAPI receives:

| Variable  | Value            | Type    |
| --------- | ---------------- | ------- |
| `min_age` | 20               | int     |
| `max_age` | 30               | int     |
| `db`      | Database session | Session |

### **5. Debug line by line**

```python
Student.age.between(min_age, max_age)
```

Python receives:

```python
Student.age.between(20, 30)
```

SQLAlchemy generates the equivalent SQL:

```sql
SELECT * FROM student_records
WHERE age BETWEEN 20 AND 30;
```

**Important:** `BETWEEN` includes both boundaries. So age 20 and age 30 are also included.

If you don't use `.between()`, you can write:

```python
Student.age >= min_age,
Student.age <= max_age
```

Both approaches work.

# **Lesson 7.4 – Handling invalid filter values**

### **1. What is it?**

It means checking whether the frontend has sent a valid value before using it in a database query.

Example: Age must be a number, but frontend sends `"abc"`.

### **2. Why do we need it?**

Without validation, this line:

```python
value = int(value)
```

will raise an error if `value = "abc"`.

### **3. How to implement it?**

```python
@app.get("/students/filter")
def filter_students(field: str, value: str, db: Session = Depends(get_db)):

    allowed_fields = ["name", "age", "course"]

    if field not in allowed_fields:
        raise HTTPException(status_code=400, detail="Invalid field")

    column = getattr(Student, field)

    if field == "age":
        try:
            value = int(value)
        except ValueError:
            raise HTTPException(
                status_code=400,
                detail="Age must be a valid number"
            )

        students = db.query(Student).filter(column == value).all()

    else:
        students = db.query(Student).filter(column.ilike(value)).all()

    return students
```

### **4. What does frontend send?**

Valid request:

```plaintext
GET /students/filter?field=age&value=25
```

Variables:

| Variable              | Value           |
| --------------------- | --------------- |
| `field`               | `"age"`         |
| `value` initially     | `"25"` (string) |
| `value` after `int()` | `25` (integer)  |
| `column`              | `Student.age`   |

Invalid request:

```plaintext
GET /students/filter?field=age&value=abc
```

Debug flow:

1. `field = "age"`
2. `value = "abc"`
3. Python executes `int("abc")`.
4. Python raises `ValueError`.
5. `except ValueError` catches it.
6. FastAPI returns HTTP 400 with `"Age must be a valid number"`.

**If we don't use this:** The invalid conversion can produce an unhandled server error (HTTP 500).

# **Lesson 7.5 – Optional filtering**

### **1. What is it?**

Optional filtering means the frontend can send a filter value or leave it out.

For example:

- If frontend sends `course=Python`, show Python students.
- If frontend sends nothing, show all students.

### **2. Why do we use it?**

In real applications, users may want to apply filters only when needed.

Without optional filtering, the frontend would have to send every filter parameter even when the user doesn't want to filter.

### **3. How to implement it?**

```python
@app.get("/students", response_model=list[StudentResponse])
def get_students(
    course: str | None = None,
    age: int | None = None,
    db: Session = Depends(get_db)
):

    query = db.query(Student)

    if course is not None:
        query = query.filter(Student.course.ilike(course))

    if age is not None:
        query = query.filter(Student.age == age)

    students = query.all()

    return students
```

### **4. What does frontend send?**

**Case 1: Only course**

```plaintext
GET /students?course=Python
```

Variables:

```python
course = "Python"
age = None
```

Query:

```python
query = query.filter(Student.course.ilike("Python"))
```

**Case 2: Only age**

```plaintext
GET /students?age=25
```

Variables:

```python
course = None
age = 25
```

Query:

```python
query = query.filter(Student.age == 25)
```

**Case 3: Both filters**

```plaintext
GET /students?course=Python&age=25
```

Variables:

```python
course = "Python"
age = 25
```

Both conditions are applied using AND.

**Case 4: No filters**

```plaintext
GET /students
```

Variables:

```python
course = None
age = None
```

Neither `if` condition executes, so:

```python
students = query.all()
```

Returns all students.

### **5. What is&#x20;**`query`**&#x20;here?**

Initially:

```python
query = db.query(Student)
```

It represents a SQLAlchemy query before execution.

When we add a filter:

```python
query = query.filter(Student.age == 25)
```

It represents a query with the age condition.

Finally:

```python
students = query.all()
```

Executes the query and returns a list of Student objects.

## **Your filtering progress**

**Filtering**

Completed

- Basic filtering
- AND / OR conditions
- Dynamic filtering
- Case-insensitive filtering
- Range filtering
- Invalid value handling
- Optional filtering

**Next:** You can move to Lesson 7.3 – Searching with `LIKE`, `ILIKE`, and partial text matching, as a separate topic from filtering.