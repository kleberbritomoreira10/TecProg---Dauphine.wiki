# Style Sheet C and C++

1 - [Naming Conventions](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#1---naming-conventions)<br>
2 - [Constants](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#2---constants)<br>
3 - [Boolean](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#3---boolean)<br>
4 - [Global vs. Local Variables](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#4---global-vs-local-variables)<br>
5 - [Array](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#5---array)<br>
6 - [Pointers and reference](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#6---pointers-and-reference)<br>
7 - [Coding​ ​ language](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#7---coding--language)<br>
8 - [Strings](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#8---strings)<br>
9 - [Line Length](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#9---line-length)<br>
10 - [Identation](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#10---identation)<br>
11 - [Control​ ​ Structure:​ ​ IF](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#11---control--structure--if)<br>
12 - [Control​ ​ structure:​ ​ Switch](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#12---control--structure--switch)<br>
13 - [Repetition ​ structure:​ ​ While](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#13---repetition--structure--while)<br>
14 - [Repetition ​ structure:​ ​ For](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#15---comments)<br>
15 - [Comments](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#comments)<br>
16 - [Header Style](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#16---header-style)<br>
17 - [Exception handling](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#17---exception-handling)  
18 - [Writing Doc Comments](https://github.com/kleberbritomoreira10/TecProg---Dauphine/wiki/Style-Sheet#18---writing-doc-comments)
19 - [Comments for Data Declarations]()

## 1 - Naming Conventions:

* Domain abbreviations in method names, variables, constrains,  classes and attributes should be avoided. Do not use names and letters without a well-defined, easily understood meaning. Always use meaningful names.

:smiley: **Good example:** 

```cpp
    tower ();
```
:weary: **Bad Example:**
```cpp
    twr();
```
* For declaration:
  * Class name
  * Name Of Enums
  * Name Interfaces

**Snake case:** Writes compound words or phrases in which the elements are separated with one underscore character (_) and no spaces, with each element's initial letter usually uppercased within the compound and the first letter upper and the first letter after underscore also — as in "Hello_Word". If have more word, the same pattern above will applied.  

:smiley: **Good example:**

```cpp
    class Country_Region
    {
        enum Distance
        {
            London_Manchester,
            London_Cardiff,
            London_Liverpool
        };
    }
```
       
:weary: **Bad Example:**
```cpp
    class Country_region
        enum distance
        {
            London_manchester,
            London_cardiff,
            London_liverpool
       };
```
* For declaration:
  * attributes
  * variables
  * methods

**Snake case:** Writes compound words or phrases in which the elements are separated with one underscore character (_) and no spaces, with each element's initial letter usually lowercased within the compound and the first letter after underscore also lower case—as in "foo_bar". If have more word, the same pattern above will applied.

:smiley: **Good example:**
```cpp
    int do_stuff ( int some_number ) 
    {
        return some_number * 2;
    }
```

:weary: **Bad Example:**
```cpp
    int doStuff(int someNumber){
        return someNumber*2;
    }
```
* Initialize all variables when declaring

:smiley: **Good example:**
```cpp
    int velocity_car = 0;  
```
:weary: **Bad Example:**
```cpp
    int velocity_car;
```
## 2 - Constants

* Constants are written in all capital letters. Underscores may be used to separate words. For example, MAX_SIZE, E, PI;

:smiley: **Good example:**
```cpp
    MAX_SIZE, E, PI;
```
:weary: **Bad Example:**
```cpp
    max_Size, e, Pi;
```
* Use all uppercase letters, with underscores, for #ifndef/#define/#endif. For example:

:smiley: **Good example:**
```cpp
    #ifndef TIMEFILE_H, #define TIMEFILE_H;
```
:weary: **Bad Example:**
```cpp
    #ifndef timeFile_h, #define timeFile_h;
```
## 3 - Boolean

* Boolean variables should be named so that they state the affirmative action.

:smiley: **Good example:**
```cpp
    bool valid;  //Use this affirmative form.
```
:weary: **Bad Example:**
```cpp
    bool notValid; //Avoid this
```
## 4 - Global vs. Local Variables

* Declare variables to be local to the function(s) in which they are used. 
* Place named constants as local as possible.
* Do not use global variables to get around the need to pass parameters.

## 5 - Array

* Array with one dimension, or with more than one, use a single space only for separate the equal sign, to separate the brackets  and also to separate values inside on the same array.

:smiley: **Good example:**
```cpp
    int test_score [ ] = { 74, 87, 91 };
    char grades [ 5 ];
    char matrix [ 32 ] [ 16 ];
```
:weary: **Bad Example:**
```cpp
    int test_score[ ]={ 74,87,91 };
    char grades[ 5 ] ;
    char matrix[ 32 ][ 16 ] ;
```
## 6 - Pointers and reference

* C++ pointers and references should have their reference symbol next to the name rather than to the type.

:smiley: **Good example:**
```cpp
    float *pointer_name;
    int  &reference_name; 
```
:weary: **Bad Example:**
```cpp
    float* pointer_name;
    int& reference_name; 
```
## 7 - Coding​ ​ language

* The​ ​ coding​ ​ language​ ​ for​ ​ programming​ ​ techniques​ ​ applying​ ​ is​ ​ English.

## 8 - Strings

* Strings must​ ​ be​ ​ written​ ​ between​ ​ double​ ​ quotes​ ​ ”.

:smiley: **Good example:**
```cpp
    ask_name = "Whats is your name? ";
```
## 9 - Line Length

* Avoid lines longer than 120 characters. When a statement won't fill in a single line, it may be necessary to break it.

## 10 - Identation

* When using braces, open on the below line to which it was called and close vertically aligned with the name to which called it. It include functions, class, control​ ​ structure and repetition among others.
* Indent with 2 spaces — pick one and stick with it. Be consistent. Do not indent with the TAB key — your indents will generally be way too wide.
* The​ ​ next​ ​ line​ ​ after​ ​ the​ ​ class​ ​ signature or file​ ​ have​ ​ to​ ​ be​ ​ a ​ ​ blank​ ​ line.
* All files finish with blank lines.

:smiley: **Good example:**
```cpp
    void state_moving_crouch ()
    {
        this -> player -> max_speed *= 2;
        this -> player -> speed = 20;
    }
```
:weary: **Bad Example:**
```cpp
    void state_moving_crouch(){
    this->player->maxSpeed *= 2;
    this->player->speed = 20;}
```
## 11 - Control​ ​ Structure:​ ​ IF
* There​ ​ must​ ​ have​ ​ a ​ ​ blank​ ​ space​ ​ immediately​ ​ after​ ​ the​ ​ keyword​ ​ if.
* There​ ​ must​ ​ have​ ​ a ​ ​ blank​ ​ space​ ​ between​ ​ the​ ​ parentheses​ ​ and​ ​ the​ ​ if condition.
* ​The​ ​ comparison​ ​ operators​ ​ must​ ​ have​ ​ a ​ ​ blank​ ​ space​ ​ immediately​ ​ to​ ​ the​ ​ left and​ ​ the​ ​ right.​ ​If​ ​ line​ ​ exceed​ ​ 80​ ​ characters,​ ​ it​ ​ must​ ​ be​ ​ broken​ ​ into​ ​ multiple​ ​ lines​ ​ and​ ​ the condition​ ​ must​ ​ be​ ​ aligned​ ​ with​ ​ the​ ​ previous​ ​ one.
* Braces must open in the below line the conditional structure, aligned vertically. Closing with the same aligned. 
* ​The​ ​ body​ ​ must​ ​ be​ ​ written​ ​ between​ ​ braces, skipping 1 line,​ ​ even​ ​ when​ ​ it​ ​ is​ ​ a ​ ​ single​ ​ line.
​ 'Else​ ​ if'​ ​ or​ ​ 'else'​ ​ must​ ​ be​ ​ initiated​ ​ on​ ​ the​ ​ same​ ​ line​ ​ of​ ​ the​ ​ closing​ ​ braces.
* After​ ​ all​ ​ 'if'​ ​ or​ ​ 'else​ ​ if'​ ​ structure,​ ​ an​ ​ 'else'​ ​ structure​ ​ is​ ​ always​ ​ needed.
* Avoid nested if statements — they can become very hard to understand and debug.

:smiley: **Good example:**
```cpp
    if​ ​( ​person_age​​ < ​18​ &&​ ​//​ ​There​ ​ is​ ​ more​ ​ than​ ​ 80​ ​ characters​ ​ here
        person_vip ==​ NULL )​ ​
    {
        cout ​<< "Not​ ​ authorized​ ​ to​ ​ drive!"​ ;
    }​ else​ ​
      {
            //​ ​ . ​ ​ . ​ ​ .
      }
    }

    if​ ( week_day​ ​==​ ​1 ) 
    ​{
        cout​ <<​  "Sunday"​ ;
    }​ else​ if​ ​( week_day​​ ==​ ​2​ )
      {
        cout​ << ​ "Monday"​;
      }
```
:weary: **Bad Example:**
```cpp
    if(cond1) cout << 1;
    else if (cond2) cout << 2;
    else cout << 3;
```
## 12 - Control​ ​ structure:​ ​ Switch

* Defaults​ ​ and​ ​ cases​ ​ have​ ​ to​ ​ be​ ​ indented like an if statement;
* ​Statements​ ​ of​ ​ switch​ ​ case​ ​ or​ ​ default​ ​ have​ ​ to​ ​ be​ ​ in​ ​ the​ ​ next​ ​ line​ ​after braces  and indented. 
 
:smiley: **Good example:**
```cpp
    switch​ ​ ( day_week​ ​) 
    {
    case​ ​ 1:
        cout​ << ​ "Sunday"​;
        break;
    case​ ​ 2:
        cout <<​ "Monday"​;
        break;
        //​ ​ ...
    default:
        cout << ​ " "​;
        break;
    }
```
:weary: **Bad Example:**
```cpp
    switch​(day_week​ ​){
    case​ ​ 1: ​cout​ << ​ "Sunday"​;
    break;
    case​ ​ 2: cout <<​ "Monday"​;
    break;
    //​ ​ ...
    default: cout << ​ " "​;
    break;
    }
```
## 13 - Repetition ​ structure:​ ​ While	

* While follows the same if pattern.

:smiley: **Good example:**
```cpp
    while ( count < number_elements ) 
    {
        sum_elements = sum_elements + 1;
    }
```
:weary: **Bad Example:**
```cpp
    while (condition) continue ;
```
* The format while(true) should be used for infinite loops.

:smiley: **Good example:**
```cpp
    while ( true ) 
    {
        //  ...
    }
```
:weary: **Bad Example:**
```cpp
    while (;;)
    {
        //  ...
    }
```
    or 
```cpp
    while(1)
    {
        //  ...
    }
```

## 14 - Repetition ​ structure:​ ​ For

* The for structure follows the same if pattern.

:smiley: **Good example:**
```cpp
    int i = 0;
    for ( i = 0;  i  <  number_elements;  i++ ) 
    {
        cout << number_elements;
    }
```
:weary: **Bad Example:**
```cpp
    for (condition) continue;
```
* Only loop control statements must be included in the for() construction.

:smiley: **Good example:**
```cpp
    sum = 0;
    for( i = 0;  i < 100;  i++ ) 
    {
        sum += value [ i ];
    }
```
:weary: **Bad Example:**
```cpp
    for(i =  0; sum = 0; i < 100; i++)
    {
        sum +=value[i];
    }
```
## 15 - Comments

* Comments begin with capital letter
* Use only // in comments to one line

:smiley: **Good example:**
```cpp
    // This is a simple comment.
```
:weary: **Bad Example:**
```cpp
    /*This is a simple comment*/	
```
* Comments with more than one line should start with / * and close with * / following the structure of the following example:

:smiley: **Good example:**
```cpp
    /* This function calculates the profit
     * of the month in the sales department */
```
:weary: **Bad Example:**
```cpp
    // This function calculates the profit
    // of the month in the sales department 
```
## 16 - Header Style
* There should always be the file name
* There must always be the purpose of this file
* There must always be the license name
* There must always be the name of the project
* There must always be the name of the college.

:smiley: **Good example:**
```cpp 	  
    	  /* Nome do Jogo 
    	   * Universidade de Brasília - FGA
    	   * Técnicas de Programação, 2/2017
    	   * @file name_of_file.cpp
    	   * A description which can be long and explain the complete
    	   * functionality of this module even with indented code examples.
    	   * Class/Function however should not be documented here*/
```
## 17 - Exception handling:
The exception handling follows the same pattern already presented here for conditional if and else.  
The catch will begin after a simple space in the same line to which the try key closes.  

:smiley: **Good example:** 

```cpp
          Try 
          {
            new_phrase = phrase.toUpperCase();
          } catch(.....) // CATCH OF THE POSSIBLE EXCEPTION. 
            {
              // Exception handling
              cout << "The initial phrase is null, it was assigned a default value";
              phrase = "empty phrase";
              newPhrase = phrase.toUpperCase();
            }
```

## 18 - Writing Doc Comments
A doc comment is written in HTML and must precede a class, field, constructor or method declaration. It is made up of two parts -- a description followed by block tags. In this example, the block tags are @param (methods and constructors only), @return(methods only), and @see(refer to another symbol or resource that may be related to the one being documented).

:smiley: **Good example:** 

```cpp
/* 
Updates the position of the dynamic entity
Update is based on what input was recieved, and the players velocity.
@param dt_ : Delta time. Time elapsed between one frame and the other
@return A bool array with the sides the DynamicEntity collided.
@see StateBoss::exit
*/
```

## 19 - Comments for Data Declarations
Use endline comments to annotate data declarations Endline comments are useful for annotating data declarations because they don’t have the same systemic problems as endline comments on code, provided that you have enough width. With 132 columns,you can usually write a meaningful comment beside each data declaration:

:smiley: **Good example:** 

```cpp

int boundary = 0; // upper index of sorted part of array
String insertVal = BLANK; // data elmt to insert in sorted part of array
int insertPos = 0; // position to insert elmt in sorted part of array 

```