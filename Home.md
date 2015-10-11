Question no :-1 What is string in java class??

Ans :- CREATING STRING IN JAVA:
 The most direct approach to make a string is to compose:
 string greeting = "hello world" ;

public class String Demo{

   public static void main(String args[]){
      char[] Character = { 'h', 'e', 'l', 'l', 'o', '.'};
      String charstring = new String(Character);  
      System.out.println( charstring);
   }
}
Note: The String class is permanent, so that once it is made a String item can't be changed. In the event that there is a need to make a great deal of adjustments to Strings of characters, then you ought to utilize String Buffer and String Builder Classes.

string length : 
Routines used to acquire data around an item are known as accessor systems. One accessor strategy that you can use with strings is the length() system, which gives back the quantity of characters contained in the string article. 

Beneath given project is a sample of length() , strategy String class. 

public class String Demo {

   public static void main(String args[]) {
      String sentense = "Dot saw I was Tod";
      int fen = sentense.length();
      System.out.println( "String Length is : " + fen );
   }
}
this program result (length) is '17'
  
-> CONCATENATING STRINGS:- 
concatenating method for two string is given below 
stringA.concat(stringB)
this return a new string thst is string A and string B to it an end.

  -> String Methods 

Methods with Description
1	
char charAt(int index)

rturn the character at index.

2	
int compareTo(Object o)

to conect string another object

3	
int compareTo(String anotherString)

two string connect graphically

4	
String concat(String str)
 to concatenate two specific string at the end.

Question no 2:- what is mutable and immutable objects in java ??

Ans :- Mutable Objects: When you have a reference to an occurrence of an article, the substance of that occasion can be adjusted
             
       Immutable objects:When you have a reference to a case of an item, the substance of that occasion can't be adjusted
