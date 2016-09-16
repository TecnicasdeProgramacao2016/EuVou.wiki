## Sumário
1. Declaração de Nomes  
1.1. Váriaveis: Use the camelCase standard.<br />
1.2. Classes: Use the camelCase standard with the first letter in uppercase.<br />
1.3. Métodos: Use the camelCase standard. Don't use spaces between variables or types and the braces.<br />
1.4. Abreviações: Use it just in variables, and, when declared, and should have and comentary explaining it<br />

2. Identação
2.1. Chaves <br />
2.2. Parênteses <br />
2.3. Chaves <br />

3. Headers

4. Comentários

5. Marcadores

6. Operações e Atribuições de Sinais

7. Javadoc

8. Referências

##1. Declaração de nomes
### **1.1 Variáveis: Use CamelCase como padrão.**
Ex1: 
```java		
private int itemId; //this is fine
```
Ex2: 
```java		
private int   itemId;  //permitted, but future edits 
```	

### **1.2 Classes: Use camelCase como padrão. Além disso, a primeira letra de cada variável deve estar em letra maiúscula.**
Ex1:
```java		
public class EventConsultation extends AppCompatActivity implements RadioGroup.OnCheckedChangeListener
{
}
```		
Ex2:
```java		
public class LoginActivity extends AppCompatActivity implements View.OnClickListener 
{
}
```		


### **1.3 Métodos: Use  camelCase como padrão. Não utilize espaços entre variáveis ou colchetes.**
Ex1: 
```java		
protected void onCreate(Bundle savedInstanceState)
{
}
```		
Ex2:
```java		 
private void initViews()
{
}
```		

### **1.4 Abreviações: Utilize abreviações apenas para variáveis, e quando declaradas, estas devem apresentar um comentário explicativo.**
Ex1:
```java		
app //Aplication
```		
Ex2:
```java		
int id = item.getItemId(); //id is a identifier
```	
<br />
<br />
<br />

## 2. Identação

### **2.1. Chaves**
Quando utilizar chaves "{" e "}", utilize na linha de baixo. Utilize um tab tamanho quatro depois da declaração de todos os escopos.
Ex1: 
```java		
if(isPasswordValid == false)
{
    passwordField.requestFocus();
    passwordField.setError(loginValidation.getInvalidPasswordMessage());
}
else
{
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
}
```		
Exceções: No try-catch, a parte do "catch" deve estar na mesma linha.
Ex1:
```java		
try
{
    json = new JSONObject(str);
}catch (JSONException exceptionJSON)
{
    exceptionJSON.printStackTrace();
}
```		

### **2.2. Parênteses**
Com parentetes, não utilize espaço depois deles.
Ex1:
```java		
function(int variable)
```		


### **2.2. Colchetes**
Com colchetes, não utilize espaço depois deles.
Ex1:
```java		
full_name[1] = "Name"
```		

### **2.3. Quebra-de-linha**
Cada linha deve ter no máximo 100 carácteres, e se isto for ultrapassado deve utilizar a quebra de linha. Na linha abaixo a identação, começa com o alinhamento com outras declarações.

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
Toda classe deve ter um header como o nome do arquivo e o propoósito.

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

## **4. Comentários**
Todos comentários devem estar em inglês, começando com letra maíuscula. Para comentários de uma linha utilize "//", e para comentários maior que uma linha "/**/".
Ex1:
```java		
//Inflate the menu
```		
Ex2: 
```java		
/*
 *Validates and set user alteration
 *to  user
 */
```

<br />
<br />
<br />

## **5. Marcadores**
 Quando uma parte do código precisa  de refatoração. //BAD CODE
Ex1: 
```java		
int r = a + b  //BAD CODE
```		
Se já foi inicializado a refatoração do código e isto ainda não foi terminado. 
Ex2:
```java		
//NOT FINISHED
```		
Ex3:
```java		
funtion(param1,param2)
{
     //NOT FINISHED
}
```	
Quando uma condicional tiver tiver um "default" que não faz nada, um marcador "NOTHING TO DO" precisa ser incluído.

Ex1: 
```java		
switch (variable)
{
     case 1:
          x++;
          break;

     case 2:
          x--;
          break;
   
     default: 
          //NOTHING TO DO
    
}
```		

<br />
<br />
<br />


## **6. Operações e Atribuições de Sinais**

Ambos devem usar como padrão: Espaço entre palavras ou números.

Ex1: 
```java		
for(int i = 0; i < idCategories.size(); i++)
{
}
```		
Ex2:
```java		
b = c + a;
```
Ps: No exemplo um, note que para a operação de incremento não é utilizado espaço entre o número e o operando.

## **7. Javadoc **

A formatação baśica do javadoc é exemplicada a baixo. Esta técnica  deve ser utilizada em métodos e classes.
Ex1:
```java
/**
 * Javadoc Example
 */
```

Ex2:

```java
/** Comment of one line in Javadoc */
```
## **8. Referências **