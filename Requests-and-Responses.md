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