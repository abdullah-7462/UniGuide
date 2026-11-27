# UniGuide: Study Plan Guide

UniGuide is an interactive web guide to the **Bachelor of Computer Science study plan (CSC 40, version 8)** of the College of Computer Engineering and Sciences in Al-Kharj, Prince Sattam bin Abdulaziz University (PSAU). It shows the plan by level, from Level 1 to Level 8. Students can search for any course, read its details, and follow its prerequisites in both directions.

The project was built for **Software Engineering Fundamentals (SE 2111)**.

---

## Problem

Students get the study plan as a static table. The table lists the courses of each level, but students cannot search it for a course. A course's prerequisite is hard to find, and the table does not show which later courses depend on it. As a result, students check several sources or ask senior students.

## Solution

UniGuide puts the whole plan in one place:

- **36 compulsory courses** across 8 levels (110 credit hours).
- **20 elective hours** from Islamic culture courses and Computer Science electives.
- **130 credit hours** in total.

UniGuide does not handle registration, grades, or official academic advising.

---

## Users

| Role | What they do |
|---|---|
| Student | Browses levels, searches courses, and reads each course page. |
| Content Administrator | Adds, edits, and deletes course records. |

Both roles sign in on the same login page with a University ID and password.

---

## Folder contents

```
UniGuide/
├── README.md                              This file
├── UniGuide_SE2111_Project_Report.docx    Project report
├── UniGuide_SE2111_Project.zip            Report and diagrams in one archive
├── diagrams/                              Diagrams and UI designs (SVG)
└── websites/                              The five interactive websites (HTML)
```

### Diagrams (`diagrams/`)

| File | Content |
|---|---|
| `fig01_mvc_architecture.svg` | Architecture (MVC) |
| `fig02_gantt_work_plan.svg` | Work plan (Gantt chart) |
| `fig03_activity_diagram.svg` | Activity diagram |
| `fig04_use_case_diagram.svg` | Use case diagram |
| `fig05_sequence_search_course.svg` | Sequence diagram: Search Course |
| `fig06_sequence_manage_course.svg` | Sequence diagram: Manage Course |
| `fig07_class_diagram.svg` | Class diagram |
| `fig08_ui_login.svg` | UI design: Login |
| `fig09_ui_home_levels.svg` | UI design: Home and Levels |
| `fig10_ui_search_results.svg` | UI design: Search Results |
| `fig11_ui_course_details.svg` | UI design: Course Details |
| `fig12_ui_admin_course_editor.svg` | UI design: Admin Course Editor |

The UI screens were designed in Figma first.

---

## Interactive websites (`websites/`)

Each UI design (fig08 to fig12) is built as a standalone website. Each site is a single HTML file that contains its styles, scripts, and data. It needs no server or installation.

| Website | File | What you can try |
|---|---|---|
| Login | `01-login.html` | Field validation and one error message for any failed sign-in. Sign-in pauses for 30 seconds after 5 failed attempts. You can show the password and switch between Arabic and English. |
| Home and Levels | `02-home-levels.html` | Select any level to list its courses. You can search, view the electives, sort the table, and open course details in a window. |
| Search Results | `03-search-results.html` | Results appear as you type. Codes work in any form, such as عال 2311, عال2311, or 2311. You can filter compulsory and elective courses and see the "No courses found" state. |
| Course Details | `04-course-details.html` | Move from a course to its prerequisite and to the courses that require it, or go back to its level. |
| Admin Course Editor | `05-admin-course-editor.html` | Add, edit, and delete courses. The form checks the fields: credit hours must be from 1 to 9, and course numbers must be unique. You cannot delete a course that other courses require. |

Each site also has its own folder, for example `websites/01-login/index.html`.

### How to run

1. Open the `websites` folder.
2. Double-click any HTML file to open it in a browser (Chrome, Edge, Firefox, or Safari).
3. An internet connection is recommended to load the Alexandria font. Offline, the sites use the system font.

### Test accounts

| Role | University ID | Password |
|---|---|---|
| Student | `443100123` | `Psau@2026` |
| Content Administrator | `100200300` | `Admin@2026` |

The login page has two buttons that fill in these accounts for you.

### Notes on the data

- The number of courses and credit hours in each level matches the report. Some course names and descriptions are **sample data** for the prototype, not the official course list of the plan.
- Changes made in the Admin Course Editor are saved in your browser only. To restore the original data, use "Restore original data" (استعادة البيانات الأصلية) below the course list.

### Technologies

- HTML, CSS, and JavaScript, with no external libraries.
- Arabic right-to-left interface that adapts to mobile screens (from 360 px wide).
- Alexandria font from Google Fonts, with colors taken from the PSAU website identity.

---

## Team

- **Course Instructor:** Abdullah Al-Bunyan
- **Students:**
  1. Abdullah Al-Sharia
  2. Faisal Al-Shahrani
  3. Ahmed Al-Maliki

---

> UniGuide is for information only and does not replace official academic advising.
# UniGuide
