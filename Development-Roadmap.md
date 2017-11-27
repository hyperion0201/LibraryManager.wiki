
![logo](https://camo.githubusercontent.com/9cf76f2bd4230c106e7ea7c8b557a5afb4df85d7/68747470733a2f2f7261772e6769746875622e636f6d2f6164616d2d702f6d61726b646f776e2d686572652f6d61737465722f7372632f636f6d6d6f6e2f696d616765732f69636f6e34382e706e67) 
# Development Roadmap
> This is my Roadmap for this project. It shows you how i created this.         
> So, where we should be begin for developing this app?
## Using C99 without structure (object definition)
### * Beginning header creating
> According to the original, i have :
####  * Resoures definition
| Name | Function  |
|------| ----   |
| StudentComponents.h  | Students info |
| BookComponents.h |  Books info |
| LibraryComponents.h| Library cards info|
| StudentManagement.h | declaring functions related to students |
| BookManagement.h | declaring functions related to books processing |
| LibraryCard.h | declaring functions related to cards processing |

#### * Core header files
| Name | Function |
|-----|-----|
| Introduction.h | declare about and menu functions |
| MainActivity.h | declare main functions | 
| Statistics.h | declare stats functions |

### How to declare core variables ?
> Because in my additional functions, i used the public variables from students to books, to libary cards. 
 
 For example, the returning card and borrowing card must show us name of students, book's name, and more. But we can't using them due to the static variable, so how can i do ?
 
 The solution here is extend all variables, using "extern" keyword in component header files, and declaring it again in component .cpp files :
 - Using "extern" keyword in StudentComponents.h
 ```
 extern char LibraryID[Max][25];
 extern char Name[Max][25];
 extern int studentcounter;
 <continue declaring...>
 ```
 - And we declare it again, and initial variables(if necessary) in .cpp files :
 ```
 char LibraryID[Max][25];
 char Name[Max][25];
 int studentcounter =  0;
 <continue declaring...>
 ```
 Same for BookComponents, LibraryComponents.

| Name | Function |
|-----|-----|
| StudentComponents.cpp | declare again and initial student variabls |
| BookComponents.cpp | declare again and initial book variables |
| LibraryComponents.cpp | declare again and initial card variables |

### Core source files 
### * Vietnamese language interface
| Name | Function | 
|-----|-----|
| Introduction.cpp | defining introduction, menu of each topic |
| LibraryCard.cpp | defining card functions such as card menu,.. |
| StudentManagement.cpp | defining functions related to student management |
| BookManagement.cpp | defining functions related to book management |
| MainActivity.cpp | defining main function in vi-VN language | 
| Statistics.cpp | defining stats functions |

### * English language interface
| Name | Function | 
|----| -----|
| IntroductionENG.cpp | defining intro, menu in en-US lang |
| StudentManagementENG.cpp | defining functions related to student management in en-US lang |
| LibraryCardENG.cpp | defining card functions in en-US lang |
| BookManagementENG.cpp | defining functions related to book management in en-US lang |
| StatisticsENG.cpp | defining stats functions in en-US lang |
| MainActivityENG.cpp | defining main function in en-US lang | 

### * Main 
| Name | Function |
| -----| -----|
| LanguageSelection.cpp | language selection function |
| Main.cpp | application started here.

## Some problem i faced in this project :
- variable/function already defined in XXXXXX.obj 
This error occurred because i don't put the "include guard", that made the compiler defined it many times, caused this error.

Solution : put the include guard
```
#ifndef <YOURACTIVITY>
#define <YOURACTIVITY>
<declaring your variables, functions...>
#endif
```
or you can use the pargama once guard (not recommended)
```
#pragma once
<continue declaring...>
```
- i can't use the variables from A file to B file and B to A ?

The problem come, which tell me that i don't set any variables "extend", so A file can't read B's variables.

Solution : make the variable extend by put the "extern" keyword in header file, and declare it again in cpp file :

For example code, please scroll-up, i've mentioned.

- the gets() command is ignored, i can't type a string and read it by gets() command ?

As you know, when we use "scanf()" command, the pre-variable received a buffered-input, and what we typed and scanf(), still in the cache-buffer, the newline we input when we "scanf()" is being taken as an input for next "gets()" command, so when the compiler faces the "gets()" command, it got an empty string, as we knew it has been ignored.

Solution : Add in artificial "getchar()" after "scanf()" command, it should work for now. (Take a look at my project).

Example : 
```
<...>

    printf("Input a choice : ");
    scanf("%d", &choice);
    char str[200];
    printf("Input a string : ");
    gets(str);
<...>
```
If we code as this, the "str" will be received an empty string.

But if we add "getchar()" :
```
<...>

    printf("Input a choice : ");
    scanf("%d", &choice);
    char str[200];
    getchar();
    printf("Input a string : ");
    gets(str);
<...>
```
It will work now.
#### IMPORTANT : Call getchar() (or equivalent) to consume the newline before calling gets();

#### If u have any problem, go to this wiki for contributing/solving it.

MIT © Hieu Hoang Minh. 2017.


