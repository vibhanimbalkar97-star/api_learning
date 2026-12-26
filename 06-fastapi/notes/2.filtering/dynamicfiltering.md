Yes! In SQLAlchemy ORM, you can filter **string, integer, and other column types**. Let's understand step by step using your `Student` table.

## **1. How to make string filtering case-insensitive?**

Suppose your database has:

```plaintext
Python
PYTHON
python
PyThOn
```

Normal filtering:

```python
students = db.query(Student).filter(
    Student.course == "python"
).all()
```

This is case-sensitive in PostgreSQL. It may only match lowercase `python`.

**Use&#x20;**`ilike()`**&#x20;for case-insensitive matching:**

```python
students = db.query(Student).filter(
    Student.course.ilike("python")
).all()
```

Now it matches all four variations.

Remember:

- `like()` → case-sensitive pattern matching in PostgreSQL.
- `ilike()` → case-insensitive pattern matching.
- `==` → exact equality; case-sensitive for normal PostgreSQL text comparison.

## **2. Can we filter only strings?**

No. You can filter different data types.

Your Student model has three fields:

| Field  | Data type | Filtering examples            |
| ------ | --------- | ----------------------------- |
| name   | String    | Exact name, partial name      |
| age    | Integer   | Equal, greater, less, between |
| course | String    | Exact course, partial course  |

Examples:

**Filter by name:**

```python
students = db.query(Student).filter(
    Student.name.ilike("rahul")
).all()
```

**Filter by age:**

```python
students = db.query(Student).filter(
    Student.age >= 25
).all()
```

**Filter by course:**

```python
students = db.query(Student).filter(
    Student.course.ilike("python")
).all()
```

**Filter by multiple fields:**

```python
students = db.query(Student).filter(
    Student.course.ilike("python"),
    Student.age >= 25
).all()
```

Multiple conditions inside `.filter()` are combined with AND.

## **3. How to filter dynamically?**

Dynamic means frontend decides which field and value to filter by.

For example, frontend sends:

```plaintext
GET /students/filter?field=age&value=25
```

FastAPI receives:

```python
field = "age"
value = "25"
```

Notice: query parameters normally arrive as strings unless FastAPI converts them using a declared type.

We can use `getattr()` to select the ORM column dynamically.

```python
allowed_fields = ["name", "age", "course"]

if field not in allowed_fields:
    raise HTTPException(status_code=400, detail="Invalid field")

column = getattr(Student, field)

students = db.query(Student).filter(
    column == value
).all()
```

But there is one important issue: `value` is still a string. For age, we should convert it to an integer.

## **4. Complete beginner-friendly dynamic filtering API**

For now, let's use separate handling for string and integer fields:

```python
@app.get("/students/filter")
def filter_students(
    field: str,
    value: str,
    db: Session = Depends(get_db)
):
    allowed_fields = ["name", "age", "course"]

    if field not in allowed_fields:
        raise HTTPException(status_code=400, detail="Invalid field")

    column = getattr(Student, field)

    if field == "age":
        value = int(value)
        query = db.query(Student).filter(column == value)
    else:
        query = db.query(Student).filter(column.ilike(value))

    return query.all()
```

Example requests:

| Frontend request             | Result                       |
| ---------------------------- | ---------------------------- |
| `?field=name&value=rahul`    | Name Rahul, case-insensitive |
| `?field=age&value=25`        | Age exactly 25               |
| `?field=course&value=python` | Python, case-insensitive     |

For production, also validate invalid integer input and handle partial matching separately.

## **5. Important: Exact match vs partial match**

For string fields:

```python
# Exact match, case-insensitive
Student.name.ilike("rahul")

# Name starts with rah
Student.name.ilike("rah%")

# Name ends with hul
Student.name.ilike("%hul")

# Name contains ah
Student.name.ilike("%ah%")
```

For integer fields:

```python
Student.age == 25
Student.age > 25
Student.age < 25
Student.age >= 25
Student.age.between(20, 30)
```

## **Quick revision**

| Requirement            | SQLAlchemy                    |
| ---------------------- | ----------------------------- |
| Exact string           | `Student.name == "Rahul"`     |
| Case-insensitive exact | `Student.name.ilike("rahul")` |
| Partial string         | `Student.name.ilike("%rah%")` |
| Integer equal          | `Student.age == 25`           |
| Integer greater        | `Student.age > 25`            |
| Integer less           | `Student.age < 25`            |
| Between two ages       | `Student.age.between(20, 30)` |
| Dynamic column         | `getattr(Student, field)`     |

**One important interview point:** `getattr()` selects the column dynamically, but always validate the field using an allowlist. Also validate and convert the value according to the column's data type.

Next, practise writing a single dynamic filtering API that supports `name`, `age`, and `course`, including partial string searches and comparison operators.

Your code is almost correct. The only mistake is here:

```python
Student.course.ilike(course) == course
```

You should **not compare&#x20;**`ilike()`**&#x20;with&#x20;**`== course`. `ilike()` already performs the comparison.

### **1. Correct code**

```python
@app.get("/student", response_model=list[StudentResponse])
def filter_student(course: str, db: Session = Depends(get_db)):

    students = db.query(Student).filter(
        Student.course.ilike(course)
    ).all()

    print(course, students, len(students))
    return students
```

### **2. How does it work?**

Suppose frontend sends:

```plaintext
GET /student?course=python
```

FastAPI receives:

```python
course = "python"
```

Now SQLAlchemy executes:

```python
Student.course.ilike(course)
```

Which is equivalent to this SQL:

```sql
SELECT * FROM student_records
WHERE course ILIKE 'python';
```

It matches:

- Python
- PYTHON
- python
- PyThOn

### **3. What if you want partial matching?**

Use `%` wildcard.

```python
students = db.query(Student).filter(
    Student.course.ilike(f"%{course}%")
).all()
```

For example, if frontend sends:

```plaintext
GET /student?course=py
```

SQL equivalent:

```sql
SELECT * FROM student_records
WHERE course ILIKE '%py%';
```

This finds course names containing `py`, regardless of case.

### **4. Remember the difference**

| Code                                  | Meaning                            |
| ------------------------------------- | ---------------------------------- |
| `Student.course == course`            | Exact, case-sensitive comparison   |
| `Student.course.ilike(course)`        | Exact, case-insensitive comparison |
| `Student.course.ilike(f"%{course}%")` | Partial, case-insensitive search   |

**My suggestion:** Use `ilike(course)` when filtering an exact course name and `ilike(f"%{course}%")` when you want search-like behaviour.