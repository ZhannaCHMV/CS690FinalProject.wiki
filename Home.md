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
Development of a system to manage educational processes, including scheduling for instructors and rooms, payment tracking, and monitoring student academic progress. This is intended to enhance the efficiency of managing all the school's internal business processes.

# Use Cases
## UC 1: Making a lesson schedule

* [FR-1.1 The system shall allow scheduling a lesson for a specific subject at a specific date and time. The system must restrict time selection, making only the time available where both the selected instructor and the selected room are free.](https://github.com/ZhannaCHMV/CS690FinalProject/issues/15)

* [FR-1.2. Generating a report on the lesson schedule for a specific day](https://github.com/ZhannaCHMV/CS690FinalProject/issues/16)

* [NFR 1.1 The system must save any changes to an external file in real time every time after they are entered.]( https://github.com/ZhannaCHMV/CS690FinalProject/issues/17)

Why: Forced or accidental closure of the program should not result in the loss of already entered data.

## UC 2: Accounting for student payments

* [FR 2.1. Entering a record about a student's payment for a specific month of tuition.](https://github.com/ZhannaCHMV/CS690FinalProject/issues/18)

* [FR 2.2. Generate a report on a student displaying their current status: if payment for the current month has been made, the status is "Current"; otherwise, it is "Unpaid.](https://github.com/ZhannaCHMV/CS690FinalProject/issues/19)

## UC 3: Tracking the successful completion of a training level and the transition to the next level.

* [FR 3.1. Entering a record about the student's successful completion of the current level of study.](https://github.com/ZhannaCHMV/CS690FinalProject/issues/20)
* [FR 3.2. Transfer of a student to the next level of study. The system permits this only if there is a record indicating the successful completion of the current level.] (https://github.com/ZhannaCHMV/CS690FinalProject/issues/21)
## UC 4. Management the need for makeup lessons

* [FR 4.1. Registering a student's need for makeup lessons](https://github.com/ZhannaCHMV/CS690FinalProject/issues/22)

* [FR 4.2. Generating a report on students who need makeup lessons.](https://github.com/ZhannaCHMV/CS690FinalProject/issues/23)

## UC 5. Management for changes in the lesson schedule

* [FR 5.1. Rescheduling the lesson to a different date and time (subject to mandatory verification of teacher and room availability in accordance with rule FR 1.1).](https://github.com/ZhannaCHMV/CS690FinalProject/issues/24)

* [FR 5.2. Canceling a lesson and removing it from the current daily schedule.](https://github.com/ZhannaCHMV/CS690FinalProject/issues/25)

# Contrains

The UI will be console-based. It required to use dotnet version 10.
