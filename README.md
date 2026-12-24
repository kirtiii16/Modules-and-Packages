* What is a Module?
-> A module in Python is a file that contains functions, classes, or variables to be reused in different programs.
-> It helps in code organization and reusability.
-> A module is just a .py file that can be imported and used in another script.


* Types of Modules in Python

Type                       |       Description
                           |
Built-in Modules           |       Pre-installed modules in Python (e.g., math, os, random)
User-defined Modules       |       Created by the user (custom .py files)
Third-party Modules        |       External libraries installed via pip (e.g., numpy, pandas)

* Built-in Modules
-> Python comes with several built-in modules that provide useful functions.

-> Example: Using the math module

* User-Defined Modules
-> We can create our own modules and import them into another file.

-> Example: Creating a Module (mymodule.py)

* Importing Specific Functions or Variables
-> Instead of importing the whole module, we can import only required parts.

* Third-Party Modules
-> These modules are not built into Python and must be installed using pip.

-> Examples: numpy, pandas, requests

-----------------------------------------------------------------------------------------------------------------------------------------


* datetime module

--> The datetime module in Python allows us to work with dates and times.
--> It provides functions to get the current date & time, format dates, calculate differences, and manipulate time values

 Importing the datetime Module

✔ Common Format Codes:

Code

Meaning

Example

%Y         Year (4-digit)       2025

%m         Month (2-digit)      02

%d         Day (2-digit)        24

%H         Hour (24-hour)       14

%M         Minute               30

%S         Second               45

%A         Weekday              Monday

%B         Month Name           February


* Summary

--> datetime.datetime.now() → Get the current date & time.

--> datetime.datetime(year, month, day, hour, min, sec) → Create a custom date-time.

--> .strftime(format) → Convert datetime to string (formatting).

--> .strptime(string, format) → Convert string to datetime.

--> timedelta(days=5, hours=2) → Perform date arithmetic.


-----------------------------------------------------------------------------------------------------------------------------------------


* Time_Module

--> The time module in Python provides functions for handling time-related tasks, such as getting the current time, sleeping (delaying execution), measuring time intervals, and formatting timestamps.

--> Common Format Codes:
 

Code             Meaning              Example

%Y               Year (4-digit)       2025

%m               Month (2-digit)      02

%d               Day (2-digit)        24

%H               Hour (24-hour)       14

%M               Minute               30

%S               Second               45

%A               Weekday              Monday

%B               Month Name           February


* Summary

-->  time.time() → Get current time in seconds (epoch).

-->  time.ctime() → Convert epoch to human-readable format.

-->  time.localtime() → Convert epoch to structured time.

-->  time.strftime(format, time_obj) → Format time into a string.

-->  time.strptime(string, format) → Convert string to time object.

-->  time.sleep(seconds) → Pause execution for a given time.

-->  time.perf_counter() → Measure execution time.

-----------------------------------------------------------------------------------------------------------------------------------------

* math module

--> The math module provides various mathematical functions for arithmetic operations, logarithms, trigonometry, factorials, and more.

* Summary
--> math.sqrt(x) → Square root

--> math.pow(x, y) → Power (x^y)

--> math.factorial(x) → Factorial

--> math.log(x, base) → Logarithm

--> math.sin(), math.cos(), math.tan() → Trigonometry

--> math.pi, math.e → Mathematical constants

--> math.floor(), math.ceil(), math.trunc() → Rounding functions



