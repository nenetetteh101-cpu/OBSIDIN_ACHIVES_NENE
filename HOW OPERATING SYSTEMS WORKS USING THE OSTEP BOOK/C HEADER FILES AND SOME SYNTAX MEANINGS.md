C header files are simply code which is either defined by the user or predefined as part of the c programming language that is used to reuse already defined functions or code which is defined in another seprate c file which has the .h extension 


#PREDEFINEDHEADERFILES


| HEADER FILE  | FUNCTION                                                                                     |
| ------------ | -------------------------------------------------------------------------------------------- |
| [[stdlib.h]] | it help HOW OPERATING SYSTEMS WORKs for memory allocation  process amnagement and conversion |
| [[stdio.h]]  | it provides  inputs and output processes of the programmer                                   |
| [[string.h]] | this provides functionalities or manipulating strings                                        |
| [[math.h]]   | this header file contains math  functionalities or operations such a sin cos etc             |
| [[time.h]]   | this is used for manipulating and formatting time in a program                               |
| [[ctype.h]]  | this is used for character clarification and conversion                                      |
| [[assert.h]] | this simply check how a particular program is running                                        |
|              |                                                                                              |
|              |                                                                                              |
THE THIRD FORM OF HEADER FILE DEFINITION 
This i particular system functionality  is use for the third form of header definition in a particular program . 
So the third form of header file definition is the definition of the header file bases on a condition checking whether a particular conditon is met before using the particular  header file in the program .

WHAT IT DOES 
It uses THE MACRO NAME CONCEPT  by using #define it replaces a macro name say a place holder with first header file if the particular condition is met else it replaces it with another header file name if the next condition is met . So there for the place holder is not taken literally but is replaces with a value which is base on the truth or falsity of a particular condition 

```
#if defined(USE_LINUX)
	#define PLATFORM_HEADER "linux_io.h"
    //      ^^^^^^^^^^^^^^^ ^^^^^^^^^
    //      placeholder     replacement
#elif defined(USE_WINDOWS)
	#define PLATFORM_HEADER "win_io.h"
	//      ^^^^^^^^^^^^^^^ ^^^^^^^^^
    //      placeholder     replacement
#else 
	#define PLATFORM_HEADER <stdio.h>

#endif

#include PLATFORM_HEADER
```
``
example 2 of a Macro name definition 
==🔵Boolean.h==
```
#define BOOL int 
#define True 1
#define False 0
```

As shown in code example to on macro definitions the definition was made inside of a header file known as ==🔵Boolean.h== . This is called macro definition sharing . 
Instead of having to define thr macro name any time when working with a large number of source files . So all you have to do in any other source file now is to bring the preprocessing directive 
```
#include "Boolean.h"
```

**SHARING FUNCTION PROTOTYPES** 

Shaering function prototypes is done to solve the problem of having function definitons in one sourcefile which you would want to use in another source file 

Example 
**header.h**
```
void hex(int bar)
```
**main.c**
```
#include "header.h"
int main (void){
	hex(1);
	return 0;
	
}
```
**fun.c**
```
#include "header.h"
typedef struct{
	int x;
	int y;
	
}t_struct;

int hex(t_struct * p_bar){
	 printf("%x %x\n", p_bar->x, p_bar->y);

}
```
in case you are confused about the star (*) syntax  used in the code above move to [[POINTERS IN C]]  
