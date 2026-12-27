# Folio · Design handoff
**Yogesh Thakur / UX-COL-002 / Data Alcott Systems**

## Objective
Help a college administrator answer a student question without losing track of whose record is open. A name and ID stay together in the record picker because names alone can be ambiguous.

## Planning
The [openSIS report card guide](https://help.opensis.com/portal/en/kb/articles/how-to-view-your-report-card-in-student-portal) provided a reference for locating academic reports. Folio separates exam results from overall subject marks, then places semester totals in a printable transcript.

These are hypothetical roles for design review. No user interviews are claimed.

| Role | Task | Route |
| --- | --- | --- |
| Registrar, Mira | Check a new admission | Enrollment → Profile → Documents |
| Lecturer, Dev | Correct a mark | Attendance → Daily register → Monthly report |
| Accounts staff, Ria | Explain outstanding fees | Fees → Payments → Receipt |
| Student, Aman | Request semester evidence | Profile → Academic history → Transcript |

## Structure and interaction
The sidebar groups the dashboard, directory, profile and enrollment under Workspace. Academics covers attendance, grades and history. Administration holds fees and documents. The dashboard offers shortcuts for frequent tasks. Profile tabs preserve identity while switching between contact information and academic details.

Inter headings use 30 and 17 px. Body copy uses 14 px with 12 px secondary labels. Purple #7C3AED signals the main action on white surfaces over #F5F5F7. Ink #1A1625 carries primary text. State badges combine color with words. Cards use an 18 px radius. Figma links dissolve in 180 ms. Browser motion respects reduced-motion settings.

## Responsive decisions and learning
The first phone layout placed the Open action beyond the visible table edge. The revised rows put it beside each name. Below 1051 px a menu replaces the fixed sidebar. Below 751 px forms stack and table rows wrap. Reviewing these screens revealed why an action must stay visible even when a table has more fields than the screen can hold.

## Review checklist
Search by ID and clear the filter. Try a duplicate email and then a valid enrollment. Confirm that new records have no historical results. Change attendance and check the count. Verify a sample document. Print a transcript. Before any production implementation, specify access control, retention policies, audit history and institutional grading rules.
