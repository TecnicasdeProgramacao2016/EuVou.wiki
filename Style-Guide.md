

##1. Name's Declaration
### **1.1 Variable: Use the camelCase standard.**
Ex1: 
```java
int firstVariable;
```
Ex2: 
```java
float secondVariable;
```


There is a table of variables format:
>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img923/3764/TgOqVD.jpg)


### **1.2 Classes: Use the camelCase standard with the first letter in uppercase.**
Ex1:
```java
class Person {}; 
```
Ex2: 
```java
class MathematicProfessor extends Person {};
```

### **1.3 Methods: Use the camelCase standard. Don't use spaces between variables or types and the braces.**
Ex1:
```java
int method1(int parameter1);
```
Ex2:
```java
int method2(float parameter2);
```  

### **1.4 Abbreviations: Use it just in variables, and, when declared, and should have and comentary explaining it.**

Ex1: 

```java
app //Aplication
```

Ex2: 

```java
GHO //Global Health Organization
```

<br />
<br />
<br />

## 2. Identation

### **2.1. Curly brackets**
When using curly brackets "{" and "}", use it one line below. Use a tab size four after every scope change. 

Ex1: 

```java
if(age<18)
{
    //Code
}
```

Ex2: 

```java
switch(number)
{
    case 1:
    {
        //Use curly brackets just if the case have more than one line.
        break;
    }
    case 2:
        break;
    case 3:
        break;
    default:
        break;
}
```
Exception: In try-catch, the "catch" parte should be on the same line.

```java
try
{
  //commands
} catch
{
  //comands
}
```

### **2.2. Parentheses**
With parentheses, don't use space after or before it.

Ex1:

```java
function(int variable)
```

### **2.2. Brackets**
Whith brackets, don't use space after or before it.

Ex1: 

```java
full_name[1] = "Name"
```

### **2.3. Collum Limit**
Colluns should have a limit of 100 caracteres, and if it's surpassed we use one linebreak. In the line below the identation, starts lined up with its statement.

Ex1: 

```java
getDataTime (int month, int year, int day, int hour,
                        int minute, int second)
{
    //function
}
```

Ex2: 

```java
variablesAverage = (variable1 + variable2 + variable 3 + 
                                 variable 4)/4; 
```
<br />
<br />
<br />
## **3. Headers**
Every class should have an Header with the file's name and purpose.

Ex1:

```java
/*
* File name: arquiveName.
* File pourpose: This file have de pourpose to be an example.
*/
```

<br />
<br />
<br />

## **4. Comentaries**
All comments must be in english, starting with uppercase. For one line comment use "#", and more lines use "/**/"

Ex1: 

```java
//Comment
```

Ex2: 

```java
/*
 * Comment
 */
 ```

<br />
<br />
<br />

## **5. Markers**
The markers will only be included in the code in upercase and with the restritions bellow.

When a part of the code need future rewrite, a marker “//BAD CODE” needs to be included.
      
Ex1: 

```java
int r = a + b  //BAD CODE
```

If your already start to rewrite a code and not finished yet, a marker “//NOT FINISHED” needs to be included.
      
Ex2:   

```java
int result;

result =  firstNumber + b; // NOT FINISHED
```

When a conditional code have a default that don’t do nothing to do, a marker “NOTHING TO DO” needs to be included.

Ex: 

```java
switch (variable)
{
    case 1: 
        x++;
    case 2: 
        x--;
    default: 
        //NOTHING TO DO
}
```

<br />
<br />
<br />


## **6. Operands and Atribution Signs**

Both of them use the same standard: space between words or numbers.

Ex1: 

```java
for(int i = 0; i <= 2; i++);
```

Ex2: 

```java
b = c + a;
```
Ps: In example one, notice that for increment operation is not use space between the number and the operand.

