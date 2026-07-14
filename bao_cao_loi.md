# Phần 1: Báo cáo lỗi cấu hình quan hệ SQLAlchemy ORM

## Lỗi 1 — Quan hệ 1-1 (Student ↔ Profile)

**Tên lỗi / Loại quan hệ:** Thiếu ràng buộc unique trên khóa ngoại — quan hệ 1-1 bị biến thành 1-N

**Vị trí dòng code gây lỗi:**
```python
# class Profile
student_id = Column(Integer, ForeignKey("students.id"))
```

**Nguyên nhân gây lỗi:**
Ở tầng ORM, `relationship("Profile", ...)` mặc định là 1-N nếu không khai báo `uselist=False`. Đồng thời ở tầng DB, cột `student_id` không có `unique=True`, nên nhiều bản ghi Profile có thể trỏ về cùng một Student. Kết quả: quan hệ 1-1 bị phá vỡ cả hai tầng (DB + ORM).

**Cách khắc phục:**
- Thêm `unique=True` vào cột khóa ngoại:  
  `student_id = Column(Integer, ForeignKey("students.id"), unique=True)`
- Thêm `uselist=False` vào relationship phía Student:  
  `profile = relationship("Profile", back_populates="student", uselist=False)`

---

## Lỗi 2 — Quan hệ 1-N (Department ↔ Student)

**Tên lỗi / Loại quan hệ:** Lỗi đồng bộ ngược `back_populates` trong quan hệ 1-N

**Vị trí dòng code gây lỗi:**
```python
# class Department
students = relationship("Student", back_populates="department_id")
```

**Nguyên nhân gây lỗi:**
Tham số `back_populates` phải trỏ tới **tên thuộc tính relationship** ở model đối diện, không phải tên cột khóa ngoại. Ở `Student` thuộc tính quan hệ là `department`, còn `department_id` chỉ là cột `Column`. SQLAlchemy không tìm thấy relationship đối xứng nên đồng bộ hai chiều thất bại: không truy cập được `department.students` / `student.department` đúng cách.

**Cách khắc phục:**
Đổi từ:
```python
students = relationship("Student", back_populates="department_id")
```
thành:
```python
students = relationship("Student", back_populates="department")
```

---

## Lỗi 3 — Quan hệ N-N (Student ↔ Course)

**Tên lỗi / Loại quan hệ:** Thiếu cấu hình bảng trung gian (`secondary`) cho quan hệ N-N

**Vị trí dòng code gây lỗi:**
```python
# class Student
courses = relationship("Course", back_populates="students")

# class Course
students = relationship("Student", back_populates="courses")
```

**Nguyên nhân gây lỗi:**
Bảng trung gian `student_course` đã được khai báo bằng `Table(...)`, nhưng cả hai `relationship` không truyền tham số `secondary=student_course`. SQLAlchemy không biết dùng bảng liên kết nào để join Student–Course, nên khi truy cập/đăng ký môn học sẽ báo lỗi thiếu cấu hình association table.

**Cách khắc phục:**
Thêm `secondary=student_course` vào cả hai phía:
```python
courses = relationship("Course", secondary=student_course, back_populates="students")
students = relationship("Student", secondary=student_course, back_populates="courses")
```
