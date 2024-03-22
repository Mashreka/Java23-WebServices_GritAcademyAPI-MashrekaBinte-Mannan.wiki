
# GritAcademy API Wiki

## Introduction

Welcome to the GritAcademy API Wiki! Here you'll find documentation and additional information about the API endpoints and available data.

## Endpoints

### Students API

- `/api/students/all`: Retrieve all students.
- `/api/students/allAssociations`: Retrieve all associations between students and courses.
- `/api/students/searchCoursesByStudentId?id={studentId}`: Search courses by student ID.
- `/api/students/by-fname?fName={firstName}`: Get students by first name.
- `/api/students/by-lname?lName={lastName}`: Get students by last name.
- `/api/students/by-town?town={townName}`: Get students by town.
- `/api/students`: Add a new student.
- `/api/students/deleteStudentById?id={studentId}`: Delete a student by ID.
- `/api/students/addStudentToCourse?studentId={studentId}&courseId={courseId}`: Add a student to a course.
- `/api/students/removeStudentFromCourse?studentId={studentId}&courseId={courseId}`: Remove a student from a course.

### Courses API

- `/api/courses/all`: Retrieve all courses.
- `/api/courses/searchStudentsByCourseId?id={courseId}`: Search students by course ID.
- `/api/courses/by-name-keyword?keyword={keyword}`: Get courses by keyword in name.
- `/api/courses/by-description-keyword?keyword={keyword}`: Get courses by keyword in description.
- `/api/courses`: Add a new course.
- `/api/courses/deleteCourseById?id={courseId}`: Delete a course by ID.

## Installation

For installation instructions and prerequisites, please refer to the [README.md](README.md) file.

## Contributing

Contributions are welcome! If you find any issues or have suggestions for improvements, please open an issue or create a pull request.

