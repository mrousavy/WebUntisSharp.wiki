# WebUntisSharp Documentation

**Welcome to the WebUntisSharp wiki.**

This page will cover all calls you can make to the WebUntis server, and all responses you will get.

### Login
Create a new session and login with given credentials

```C#
await untis.Login("username", "password", "ANDROID");
```

### Logout
Logout/End the current Session.

An application should always logout as soon as possible to free system resources on the server.

```C#
await untis.Logout();
```

### GetTeachers
Get a List of all Teachers

```C#
List<Teacher> teachers = await untis.GetTeachers();
```

The `Teacher` class:
```C#
int id;
string name;
string foreName;
string longName;
string foreColor;
string backColor;
```

### GetStudents
Get a List of all Students

```C#
List<Student> students = await untis.GetStudents();
```

The `Student` class:
```C#
int id;
string key;
string name;
string foreName;
string longName;
string gender;
```

### GetClasses
Get a List of all Classes

```C#
List<Class> classes = await untis.GetClasses("schoolyearId");
```

The `Class` class:
```C#
int id;
string name;
string longName;
string foreColor;
string backColor;
int did;
```

### GetSubjects
Get a List of all Subjects

```C#
List<Subject> subjects = await untis.GetSubjects();
```

The `Subject` class:
```C#
int id;
string name;
string longName;
string foreColor;
string backColor;
```

### GetRooms
Get a List of all Rooms

```C#
List<Room> rooms = await untis.GetRooms();
```

The `Subject` class:
```C#
int id;
string name;
string longName;
string foreColor;
string backColor;
```

### GetDepartments
Get a List of all Departments

```C#
List<Department> departments = await untis.GetDepartments();
```

The `Department` class:
```C#
int id;
string name;
string longName;
```

### GetHolidays
Get a List of all Holidays

```C#
List<Holiday> holidays = await untis.GetHolidays();
```

The `Holiday` class:
```C#
int id;
string name;
string longName;
long startDate;
long endDate;
```

### GetTimegrid
Get the current Timegrid

```C#
Timegrid timegrid = await untis.GetTimegrid();
```

The `Timegrid` class:
```C#
int day; // day of the week, 1 = sunday, 2 = monday, .. 7 = saturday
TimeUnit[] timeUnits;
```

The `TimeUnit` class:
```C#
long startTime;
long endTime;
```

### GetStatusData
Get the StatusData

```C#
StatusData statusData = await untis.GetStatusData();
```

The `StatusData` class:
```C#
KeyValuePair<string, Colors> lstypes;
KeyValuePair<string, Colors> codes;
```

The `Colors` class:
```C#
string foreColor;
string backColor;
```

### GetSchoolyear
Get the current Schoolyear

```C#
Schoolyear schoolyear = await untis.GetSchoolyear();
```

The `Schoolyear` class:
```C#
int id;
string name;
long startDate;
long endDate;
```

### GetSchoolyears
Get all Schoolyears

```C#
List<Schoolyear> schoolyears = await untis.GetSchoolyears();
```

The `Schoolyear` class:
```C#
int id;
string name;
long startDate;
long endDate;
```

### GetTimetableForElement
Get a Timetable for a given Element

```C#
TimetableResult timetable = await untis.GetTimetableForElement(int elementId, int elementType, long startDate, long endDate);
```

The `TimetableResult` class:
```C#
int id;
long date;
long startTime;
long endTime;
int[] kl;
int[] te;
int[] su;
int[] ro;
string lstype;
string code;
string lstext;
string statflags;
```