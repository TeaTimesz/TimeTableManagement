# Product Requirements: 259xxx Timetable Support System

Last updated: 17 Dec 2026 · Owner: Product Owner (Thanyathorn Prathumman) · Client: Timetabling Staff, Faculty of Engineering, CMU

## Product Goal

> By the end of Release 2, faculty timetabling staff can turn last year's 259xxx timetable into a clash-free timetable and a RegCMU change list without hunting for clashes by eye.

## Success metrics

| Metric | Baseline (today) | Target (by Release 2) | How and when measured |
| :--- | :--- | :--- | :--- |
| Seeded clashes detected automatically | 0% (staff find clashes by eye in Excel) | 100%, no false alarms, under 3 s after an edit | Timestamps in the system, reported at the Release 2 review |
| Seeded data mismatches flagged automatically | 0% (checked by hand) | 100%, with both values shown | Seeded test dataset in CI; reported at Release 2 review |
| Sections carried into a new draft by the system | 0% (staff copy and edit last year's Excel by hand) | 100% of sections, no data typed by hand | Compare section count and fields of draft with source file at Release 2 review |
| Changed sections listed automatically for RegCMU | 0% (no system-generated list; time taken not yet measured) | 100%, one row per change with old and new value | Compare export with a seeded set of changes at Release 2 review |

## Epics

* **E1 Excel import & draft:** Import previous year's Excel timetable, validate rows, manage rooms and lecturers, and create a new-semester draft · [board view](https://github.com/users/TeaTimesz/projects/2)
* **E2 Section scheduling:** Add, close, and edit section details (lecturer, room, day, time, seats) · [board view](https://github.com/users/TeaTimesz/projects/2)
* **E3 Clash & completeness:** Automatically detect room capacity, room type, room sharing, lecturer conflicts, and missing data with clickable warning details · [board view](https://github.com/users/TeaTimesz/projects/2)
* **E4 Role-based access:** Role-based authentication where timetabling staff can edit data and coordinating lecturers have view-only access · [board view](https://github.com/users/TeaTimesz/projects/2)
* **E5 Curriculum & mandatory:** Manage curriculum data, display year/major/programme labels, and detect mandatory-course clashes · [board view](https://github.com/users/TeaTimesz/projects/2)
* **E6 Mismatch & comparison:** Compare current draft against last year's timetable and review mismatches across data sources · [board view](https://github.com/users/TeaTimesz/projects/2)
* **E7 RegCMU export:** Export a summary change list (old and new values) to Excel for manual entry into RegCMU · [board view](https://github.com/users/TeaTimesz/projects/2)
* **E8 Section recommendation:** Suggest optimal section counts based on expected student enrolment and room capacity · [board view](https://github.com/users/TeaTimesz/projects/2)

## Out of scope

Automatic timetable generation or optimisation; writing data back to or live API connection with RegCMU or the faculty room-booking system; combined Year 1 timetable for finding free slots; curriculum coordinators requesting extra seats; student logins and personal timetable views; editing by lecturers (coordinating lecturer is view-only); courses outside the 259xxx group; Google Calendar export, email notifications, and mobile application; exam scheduling.

## Links

[Product Backlog board](https://github.com/users/TeaTimesz/projects/2) · [Figma](https://www.figma.com/design/Lws4XJ3QXzoG3yZbBXhJpV/TimeTableManagement?node-id=0-1&t=14dm8PG5zv8XXKK9-1) · [Meeting notes (Notion)](https://app.notion.com/p/LingganGooLooGoole-LGLG-44bff254f1558237aee881b098d7b8f4?source=copy_link)
