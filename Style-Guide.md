#Scope

##1. Name
### **1.1 Variable: Use the camelCase standard.**
+ Ex1: int firstVariable;
+ Ex2: float secondVariable;

### **1.2 Classes: Use the camelCase standard with the first letter in uppercase.**
+ Ex1: class Person {}; <p>
+ Ex2: class MathematicProfessor extends Person {}; <p>


### **1.3 Methods: Use the camelCase standard.**
+ Ex1: int method1(int parameter1);
+ Ex2: int method2(float parameter2);

### **1.4 Abbreviations: Use it just in variables, and, when declared, and should have and comentary explaining it.**
+ Ex1: app //Aplication
+ Ex2: GHO //Global Health Organization

## Identation

### **Curly brackets**
When using curly brackets "{" and "}", use then one line below. Use a tab size four after every scope change. 

		Ex1: if(age<18)
			 {
				//Code
			 }

		Ex2: switch(number)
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
			 }


### **Collum Limit**
Colluns should have a limit of 100 caracteres, and if it's surpassed we use one linebreak. In the line below the identation, starts lined up with its statement.

		Ex1: getDataTime (int month, int year, int day, int hour,
						  int minute, int second)
		{
			//function
		}

		Ex2: variablesAverage = (variable1 + variable2 + variable 3 + 
							     variable 4)/4; 