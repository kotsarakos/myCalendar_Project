<img src="assets/banner.svg" width="100%" alt="myCalendar: a Java Swing calendar that reads and writes iCalendar files, lists upcoming appointments and tasks, and shows a reminder 30 minutes before each one">

<p align="center">
  <br>
  <img src="https://img.shields.io/badge/Java-17-0a0d1f?style=flat-square&logo=openjdk&logoColor=white&labelColor=0a0d1f&color=fb923c" alt="Java 17">
  <img src="https://img.shields.io/badge/UI-Swing-0a0d1f?style=flat-square&labelColor=0a0d1f&color=6366f1" alt="Swing">
  <img src="https://img.shields.io/badge/format-iCalendar_.ics-0a0d1f?style=flat-square&labelColor=0a0d1f&color=22d3ee" alt="iCalendar .ics">
  <img src="https://img.shields.io/badge/build-Maven-0a0d1f?style=flat-square&logo=apachemaven&logoColor=c71a36&labelColor=0a0d1f&color=34d399" alt="Maven">
</p>

<p align="center">
  <a href="#what-it-does"><b>What it does</b></a>
  &nbsp;&middot;&nbsp;
  <a href="#building-and-running">Building and running</a>
  &nbsp;&middot;&nbsp;
  <a href="#the-ics-format">The .ics format</a>
  &nbsp;&middot;&nbsp;
  <a href="#how-its-built">How it's built</a>
</p>

<br>

A desktop calendar in Java with a Swing interface. It keeps appointments and tasks in a standard iCalendar (`.ics`) file, the format Google Calendar, Outlook and Apple Calendar use, and pops up a reminder half an hour before each one. It was built as an object-oriented programming assignment at Harokopio University of Athens.

<br>

## What it does

| Menu | Options | What happens |
|---|---|---|
| **Files** | New, Load | Create an empty calendar file, or open an existing `.ics` file. A file is checked before it's loaded, and one that isn't valid is turned away |
| **Add** | Task, Appointment | An **appointment** has a start and a duration. A **task** has a deadline and a status. Both are written straight to the file |
| **Update** | Title, Date, Description, Duration, Deadline, Status | Change any field of an existing entry; the file is updated in place |
| **Display** | Day, Week, Month | What's still coming up before the end of the day, week or month |
| | Past Day, Past Week, Past Month | What already happened since the start of the day, week or month |
| | To-Do, Due | Unfinished tasks whose deadline is ahead, or already past |
| | All Events | Everything in the file |

**Reminders.** While the app is open, it checks the clock every second. Thirty minutes before an appointment starts, or before a task's deadline, it shows a reminder such as *You Have an EVENT at 18:00!*

<br>

## Building and running

You need **JDK 17** or newer and **Maven**.

```bash
git clone https://github.com/kotsarakos/myCalendar_Project.git
cd myCalendar_Project

mvn package
java -jar target/myCalendar-1.0-SNAPSHOT.jar
```

`mvn package` also copies the libraries the app needs to `target/lib/`. The jar looks for them in a `lib/` folder next to itself, so if you move it, move that folder with it.

Then choose **Files → Load** and pick [`myCalendar.ics`](myCalendar.ics), a sample with one appointment and one task, or **Files → New** to start an empty calendar.

> [!NOTE]
> The app reads the time through `gr.hua.dit.oop2:calendar`, a small library from the university's course, which Maven downloads from the course's GitLab package registry.

<br>

## The .ics format

A calendar file is plain text. Each appointment is a `VEVENT` and each task a `VTODO`, both with an alarm:

```
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Office Holidays Ltd.//EN
CALSCALE:GREGORIAN
BEGIN:VEVENT
CLASS:PUBLIC
DTSTAMP:20240125T180418Z
DTSTART;VALUE=DATE:20240130T180000Z
DURATION:PT2H2M
SUMMARY:Meeting With The Team
DESCRIPTION:Discuss About The Poject
BEGIN:VALARM
TRIGGER:PT0M
ACTION:DISPLAY
END:VALARM
END:VEVENT
END:VCALENDAR
```

| Line | Means |
|---|---|
| `DTSTAMP` | When the entry was created |
| `DTSTART` | When the appointment starts, or when the task was set |
| `DURATION` | How long an appointment lasts, in ISO 8601: `PT2H2M` is 2 hours and 2 minutes |
| `DUE`, `STATUS` | A task's deadline, and whether it is `COMPLETED` |
| `VALARM` | The alarm attached to the entry |

Before loading a file, the app checks its header, every entry and every alarm, and refuses a file that's incomplete or cut short.

<br>

## How it's built

```mermaid
classDiagram
    Event <|-- Appointment
    Event <|-- Task
    class Event {
        title, description, date, dateCreated
        reads, validates and writes .ics files
        lists by day, week and month
    }
    class Appointment {
        duration
        addAppointment()
    }
    class Task {
        deadline, status
        addTask()
        DueTasks(), ToDoTasks()
    }
    FramesManagement --> Event : menus and dialogs
    ListPanel --> ArrayListModel
    TaskListPanel --> ArrayListModel
```

| Class | Role |
|---|---|
| [`Main`](src/main/java/org/example/Main.java) | Starts the window and the once-a-second reminder check |
| [`Event`](src/main/java/org/example/Event.java) | The base of every entry: its fields, reading, checking and writing `.ics` files, and the day, week and month lists |
| [`Appointment`](src/main/java/org/example/Appointment.java) | An event with a duration |
| [`Task`](src/main/java/org/example/Task.java) | An event with a deadline and a status, and the To-Do and Due lists |
| [`FramesManagement`](src/main/java/org/example/FramesManagement.java) | The window, its menus and every dialog |
| [`ListPanel`](src/main/java/org/example/ListPanel.java), [`TaskListPanel`](src/main/java/org/example/TaskListPanel.java) | The panels that show a list of events or tasks |
| [`ArrayListModel`](src/main/java/org/example/ArrayListModel.java) | Connects a Java list to a Swing list |

<br>

<p align="center">
  <sub>Made by <a href="https://github.com/kotsarakos"><b>Konstantinos Kotsaras</b></a> · <a href="https://kotsaras.dev">kotsaras.dev</a></sub>
</p>
