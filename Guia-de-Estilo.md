
##1. Declaração de nomes
### **1.1 Variáveis: Use CamelCase como padrão.**
		Ex1: int firstVariable;
		Ex2: float secondVariable;

### **1.2 Classes: Use camelCase como padrão. Além disso, a primeira letra de cada variável deve estar em letra maiúscula.**
		Ex1: class Person {}; 
		Ex2: class MathematicProfessor extends Person {};


### **1.3 Métodos: Use  camelCase como padrão. Não utilize espaços entre variáveis ou colchetes.**
		Ex1: int method1(int parameter1);
		Ex2: int method2(float parameter2);

### **1.4 Abreviações: Utilize abreviações apenas para variáveis, e quando declaradas, estas devem apresentar um comentário explicativo.**
		Ex1: app //Aplication
		Ex2: GHO //Global Health Organization

<br />
<br />
<br />

## 2. Identação

### **2.1. Chaves**
Quando utilizar chaves "{" e "}", utilize na linha de baixo. Utilize um tab tamanho quatro depois da declaração de todos os escopos.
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

Exceções: No try-catch, a parte do "catch" deve estar na mesma linha.

		try
		{
		  #commands
		} catch
		{
		  #comands
		}

### **2.2. Parentheses**
With parentheses, don't use space after or before it.

		Ex1: function(int variable)


### **2.2. Brackets**
Whith brackets, don't use space after or before it.

		Ex1: full_name[1] = "Name"

### **2.3. Collum Limit**
Colluns should have a limit of 100 caracteres, and if it's surpassed we use one linebreak. In the line below the identation, starts lined up with its statement.

		Ex1: getDataTime (int month, int year, int day, int hour,
						  int minute, int second)
		{
			//function
		}

		Ex2: variablesAverage = (variable1 + variable2 + variable 3 + 
							     variable 4)/4; 

<br />
<br />
<br />
## **3. Headers**
Every class should have an Header with the file's name and purpose.

		Ex1: /* Header
		      *  File Name
		      *  File purpose
		      */

<br />
<br />
<br />

## **4. Comentaries**
All comments must be in english, starting with uppercase. For one line comment use "#", and more lines use "/**/"

		Ex1: #Comment

		Ex2: /*
		     * Comment
		     */

<br />
<br />
<br />

## **5. Markers**
 When a part of the code need future rewrite use //BAD CODE

		Ex1: int r = a + b  //BAD CODE

 If your already start to rewrite a code and not finished yet //NOT FINISHED
 
		Ex2: funtion(param1,param2)
		     {
		          //NOT FINISHED
		     }

<br />
<br />
<br />


## **6. Operands and Atribution Signs**

Both of them use the same standard: space between words or numbers.

		Ex1: for(int i = 0; i <= 2; i++);
		Ex2: b = c + a;

Ps: In example one, notice that for increment operation is not use space between the number and the operand.

