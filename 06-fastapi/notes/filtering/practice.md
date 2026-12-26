from fastapi import FastAPI, Depends, HTTPException
from app.dependencies import get_db
from sqlalchemy.orm import Session
from app.models import Student
from app.schema import StudentCreate, StudentResponse, StudentUpdate
from app.database import engine, Base
from sqlalchemy import and_, or_

app = FastAPI()

Base.metadata.create_all(bind=engine)

# post 
@app.post("/create", response_model=StudentResponse, status_code=201)
def create_student(student: StudentCreate,
                   db: Session = Depends(get_db)):
    student_data = student.model_dump()

    new_student = Student(**student_data)

    db.add(new_student)
    db.commit()
    db.refresh(new_student)

    return new_student

# get
@app.get("/students", response_model=list[StudentResponse], status_code=200)
def get_students(db:Session=Depends(get_db)):
    students = db.query(Student).all()
    return students

# get by id
@app.get("/student/{student_id}", response_model=StudentResponse, status_code=200)
def get_student(
    student_id : int,
    db: Session = Depends(get_db)
):
    student = db.query(Student).filter(
        Student.id == student_id
    ).first()

    if student is None:
        raise HTTPException(
            status_code=404,
            detail="Student not found"
        )

    return student

# put = update all fields
@app.put("/student/{student_id}", response_model=StudentResponse, status_code=200)
def put_student(student_id:int,
                student_data :StudentCreate,
                db:Session=Depends(get_db)
                ):
    student = db.query(Student).filter(Student.id == student_id).first()

    if student is None:
        raise HTTPException(
                    status_code=404,
                    detail="Student not found"
                )

    student.name = student_data.name
    student.age = student_data.age
    student.course = student_data.course

    db.commit()
    db.refresh(student)
    return student

# patch
@app.patch("/student/{student_id}", response_model=StudentResponse, status_code=200)
def update_student(student_id : int,
                   student_data : StudentUpdate,
                   db: Session = Depends(get_db)):
    
    student = db.query(Student).filter(Student.id == student_id).first()
    
    if student is None:
            raise HTTPException(
                        status_code=404,
                        detail="Student not found"
                    ) 
    update_data = student_data.model_dump(exclude_unset=True)

    for key, value in update_data.items():
        print(key,value)
        setattr(student, key, value)

    db.commit()
    db.refresh(student)

    return student

# delete
@app.delete("/student/{student_id}")
def delete_student(student_id:int,
                   db: Session = Depends(get_db)):
                       
                       student = db.query(Student).filter(Student.id == student_id).first()
                       
                       if student is None:
                               raise HTTPException(
                                           status_code=404,
                                           detail="Student not found"
                                )

                       db.delete(student)
                       db.commit()
                       return {"message": "Student deleted successfully"}

# filter by one field
@app.get("/student", response_model=list[StudentResponse])
def filter(course:str, db:Session=Depends(get_db)):
    # it is case-sensitive
    # students = db.query(Student).filter(Student.course == course).all()

    # for case insensitive use ilike
    students = db.query(Student).filter(Student.course.ilike(course)).all()


    print(students, Student.course, course, type(students))

    return students

# dynamically filtering = /student>field="age"&value=25
@app.get("/students/filter", response_model=list[StudentResponse])
def filter_students(field:str, value:str, db:Session=Depends(get_db)):
    
    allowed_fields = ["name", "age", "course"]

    if field not in allowed_fields:
        raise HTTPException(
            status_code=400,
            detail="Invalid field please choose from name, age, course"
        )
    
    column = getattr(Student, field)
    print(column, Student, field)

   
    if field == "age":
            try:
                value = int(value)
            except ValueError:
                raise HTTPException(
                status_code=400,
                detail="Age must be a valid number"
            )
            students = db.query(Student).filter(column == value)
    else: 
            students = db.query(Student).filter(column.ilike(f"%{value}%"))

    return students.all()

# filtering with AND = we use helper and_() or in filter
@app.get("/students/filter", response_model=list[StudentResponse])
def filter_student(course:str, age:int, db:Session = Depends(get_db)):
    students = db.query(Student).filter(
            Student.course.ilike(course), Student.age >= age
        ).all()
    return students

# 2nd way = helper and_() 
@app.get("/students/filter", response_model=list[StudentResponse])
def filter_student(course:str, age:int, db:Session = Depends(get_db)):
    students = db.query(Student).filter(
        and_(Student.course.ilike(course), 
            Student.age >= age)).all()
    return students

# filtering or = 2 ways | or or_()
@app.get("/students/filter", response_model=list[StudentResponse])
def filter_student(course:str, age:int, db:Session = Depends(get_db)):
    students = db.query(Student).filter(
        (Student.course.ilike(course)) |
        (Student.age >= age)).all()
    return students

# 2nd way = helper or_() 
@app.get("/students/filter", response_model=list[StudentResponse])
def filter_student(course:str, age:int, db:Session = Depends(get_db)):
    students = db.query(Student).filter(
        or_(Student.course.ilike(course), 
            Student.age >= age)).all()
    return students

# AND , OR combine, Python students older than 25.
# OR React students older than 23.
@app.get("/students/filter", response_model=list[StudentResponse])
def filter_student(db:Session = Depends(get_db)):

    students = db.query(Student).filter(
          or_(
                and_(
                      Student.course.ilike("python"),
                            Student.age > 25
                        ),
                and_(
                          Student.course.ilike("react"),
                          Student.age > 23
                        )
                    ) 
    ).all()

    return students

# Find students aged between 20 and 30.
# filter - range = between
@app.get("/students/filter", response_model=list[StudentResponse])
def filter_student(min_age:int, max_age:int,db:Session=Depends(get_db)):
    students = db.query(Student).filter(
        Student.age.between(min_age,max_age)
    ).all()

    return students


# Optional filtering
@app.get("/students/filter", response_model=list[StudentResponse])
def filter_students(course:str | None = None,
                    age:int | None = None,
                    db:Session =Depends(get_db)):
    students = db.query(Student)

    if course is not None:
        students = students.filter(Student.course.ilike(course))

    if age is not None:
        students = students.filter(Student.age == age)

    students.all()

    return students