## RAM

## Storage

## Battery

## Time

You can set your preferred time format in cmd.xml (see [Customize T_UI](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI) for further information).

T-UI follows the common Linux time format guidelines, which you can find in the following table.

## Time Format

**Format** | **Description**
--- | --- |
%a | abbreviated weekday name (e.g., Sun)
%A | full weekday name (e.g., Sunday)
%b | abbreviated month name (e.g., Jan)
%B | full month name (e.g., January)
%c | date and time (e.g., Thu Mar 3 23:05:25 2005)
%C | century; like %Y, except omit last two digits (e.g., 21)
%d | day of month (e.g, 01)
%D | date; same as %m/%d/%y
%e | day of month, space padded; same as %_d
%F | full date; same as %Y-%m-%d
%g | last two digits of year of ISO week number (see %G)
%G | year of ISO week number (see %V); normally useful only with %V
%h | same as %b
%H | hour (00..23)
%I | hour (01..12)
%j | day of year (001..366)
%k | hour ( 0..23)
%l | hour ( 1..12)
%m | month (01..12)
%M | minute (00..59)
%n | a newline
%N | nanoseconds (000000000..999999999)
%p | equivalent of either AM or PM; blank if not known
%P | like %p, but lower case
%r | 12-hour clock time (e.g., 11:11:04 PM)
%R | 24-hour hour and minute; same as %H:%M
%s | seconds since 1970-01-01 00:00:00 UTC
%S | second (00..60)
%t | a tab
%T | time; same as %H:%M:%S
%u | day of week (1..7); 1 is Monday
%U | week number of year, with Sunday as first day of week (00..53)
%V | ISO week number, with Monday as first day of week (01..53)
%w | day of week (0..6); 0 is Sunday
%W | week number of year, with Monday as first day of week (00..53)
%x | date representation (e.g., 12/31/99)
%X | time representation (e.g., 23:13:48)
%y | last two digits of year (00..99)
%Y | year

## Some examples

`%m/%d/%y`  
Output:  
`07/06/17`

`%H:%M`  
Output:  
`10:34`

`Date: %m-%d-%y%nTime: %H:%M`  
Output:  
`Date: 07-06-17`  
`Time: 10:34`