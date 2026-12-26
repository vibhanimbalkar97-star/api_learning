Your code is almost correct. There is **one main mistake**: you are printing `column` before creating it.

## **1. What's wrong?**

Your code:

```python
print(column, Student, field)
column = getattr(Student, field)
```

Python executes from top to bottom.

When it reaches `print(column, ...)`, the variable `column` does not exist yet.

You will get:

```plaintext
NameError: name 'column' is not defined
```

**Correct order:**

```python
column = getattr(Student, field)
print(column, Student, field)
```

## **2. What does&#x20;**`getattr(Student, field)`**&#x20;actually do?**

Suppose frontend sends:

```plaintext
GET /students/filter?field=course&value=python
```

FastAPI receives these values:

| Variable  | Value               | Type  |
| --------- | ------------------- | ----- |
| `field`   | `"course"`          | `str` |
| `value`   | `"python"`          | `str` |
| `Student` | Student model class | Class |

Now Python executes:

```python
column = getattr(Student, field)
```

Python internally gets the value of `field`.

So it becomes:

```python
column = getattr(Student, "course")
```

Python looks inside your `Student` model and finds its `course` column.

Therefore:

```python
column = Student.course
```

**Important:** `column` does not contain `"course"` as a string. It contains the SQLAlchemy ORM column attribute.

## **3. What will your print statements show?**

```python
column = getattr(Student, field)

print(column, Student, field)
```

If `field = "course"`, approximately:

```plaintext
Student.course <class 'app.models.Student'> course
```

If `field = "age"`:

```plaintext
Student.age <class 'app.models.Student'> age
```

If `field = "name"`:

```plaintext
Student.name <class 'app.models.Student'> name
```

## **4. How does the filter work after that?**

For `field=course` and `value=python`:

```python
students = db.query(Student).filter(column.ilike(value))
```

After substituting actual values, Python effectively executes:

```python
students = db.query(Student).filter(
    Student.course.ilike("python")
)
```

For `field=age` and `value=25`:

```python
value = int(value)
```

Now:

```python
value = 25
```

And the query becomes:

```python
students = db.query(Student).filter(
    Student.age == 25
)
```

## **5. Your corrected code**

```python
@app.get("/students/filter", response_model=list[StudentResponse])
def filter(field: str, value: str, db: Session = Depends(get_db)):

    allowed_fields = ["name", "age", "course"]

    if field not in allowed_fields:
        raise HTTPException(
            status_code=400,
            detail="Invalid field please choose from name, age, course"
        )

    column = getattr(Student, field)

    print("Column:", column)
    print("Model:", Student)
    print("Field:", field)

    if field == "age":
        value = int(value)
        students = db.query(Student).filter(column == value)
    else:
        students = db.query(Student).filter(column.ilike(value))

    return students.all()
```

**Remember this simple difference:**

- `field` = string received from frontend, e.g. `"course"`.
- `Student` = your SQLAlchemy model class.
- `getattr(Student, field)` = finds the matching model column.
- `column` = SQLAlchemy column attribute, e.g. `Student.course`.