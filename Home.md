Welcome to the CS690FinalProject wiki!# 

# Project scenario

Scenario 33 of 48

A Day in the Life of Grace
Morning
Grace opens the small music school where students take piano, guitar, and voice lessons. A parent calls asking for a beginner piano slot after school, but Grace is not sure which teachers are available. “I can’t schedule a lesson unless I know the teacher is free,” she thinks.

Late Morning
A guitar teacher asks whether a student has paid for this month’s lessons. Grace checks a notebook but only finds last month’s payment note. “A student should not be marked current unless the payment is actually recorded,” she says.

Lunch
During lunch, Grace reviews lesson rooms. Two teachers appear to be using Room 2 at the same time. “Even if the teachers are available, the room also has to be available,” she realizes.

Afternoon
A student wants to switch from beginner guitar to intermediate guitar. Grace hesitates because the teacher had mentioned the student still struggles with basic chords. “Moving levels should depend on progress, not just time spent,” she thinks.

Evening
Before closing, Grace reviews the schedule for tomorrow. Some students need makeup lessons, one teacher has a conflict, and one room is double-booked. “We need one simple way to manage teachers, rooms, payments, levels, and lesson schedules,” she thinks.

# Business Requirement
It's a simple program that provides centralized management of teachers' schedules, room occupancy, payment records, and student levels. This will solve the following problems: eliminating double bookings, clearly recording payments before confirming classes, objectively transferring students to the next level based on progress, and promptly resolving conflicts in the schedule. As a result, the school will have a transparent, controlled, and predictable management process without data loss or manual reconciliation.

# Use Cases
## UC 1: Scheduling a Lesson with Teacher Availability Check

* [FR-1. Enter a scheduling schedule based on a table filtered by teachers, instruments (piano, guitar, vocals), and time slots.](https://github.com/ZhannaCHMV/CS690FinalProject/issues/3)

* [FR-2. Checks the teacher's availability when saving a new lesson (preventing conflicts in the teacher's schedule).](https://github.com/ZhannaCHMV/CS690FinalProject/issues/4)

* [FR-3. Select the "Classroom" object and link it directly to the scheduling calendar grid.](https://github.com/ZhannaCHMV/CS690FinalProject/issues/5)

* [NFR-1. Security & Access Control:** Restrict user roles: Administrator (full access), Teacher (view schedule/rooms, input assigned student progress), Student/Parent (read-only view of their own schedule and payment status)](https://github.com/ZhannaCHMV/CS690FinalProject/issues/14)

What is the purpose of this? To prevent the teacher from accidentally changing the schedule, and to prevent the administrator from making adjustments without knowing the student's level.

## UC 2: Payment Verification Prior to Updating Student Status

* [FR-5. Report for registering student payments with specific fields for dates, amounts, and the month covered.](https://github.com/ZhannaCHMV/CS690FinalProject/issues/7)

* [FR-6. Student Status Report: The "Current" badge will be issued only if there is a confirmed payment for the current month.](https://github.com/ZhannaCHMV/CS690FinalProject/issues/8)

## UC 3: Booking a Lesson Room

* [FR-4. Implement an automatic check to ensure that the number is unique for each time interval (preventing double booking of the number](https://github.com/ZhannaCHMV/CS690FinalProject/issues/6)

## UC 4: Moving a Student to the Next Course Level

* [FR-7. A report on the student's level of education (elementary, intermediate, and advanced)](https://github.com/ZhannaCHMV/CS690FinalProject/issues/9)

* [FR-8.Student status change that allows instructors to evaluate students' progress using specific skill checklists (such as "basic chords" and "gammas")](https://github.com/ZhannaCHMV/CS690FinalProject/issues/10)

## UC 5: Evening Schedule Audit

* [FR-9. Checking the schedule for double entries](https://github.com/ZhannaCHMV/CS690FinalProject/issues/11)

* [FR-10 Schedule change Cancellation/postponement](https://github.com/ZhannaCHMV/CS690FinalProject/issues/12)

# Contrains

The UI will be console-based. It required to use dotnet version 10.
