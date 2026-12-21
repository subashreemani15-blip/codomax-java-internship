Java Fundamentals – Module 01

1. Introduction to Java
Java is a high-level, object-oriented programming language used to develop desktop, web and mobile applications.
Java Runtime Architecture:
JDK: Java Development Kit. Used to develop Java applications.
JRE: Java Runtime Environment. Provides the environment to run Java programs.
JVM: Java Virtual Machine. Executes Java bytecode.
Compilation process:
Write Java source code (.java).
Compile using javac.
Generate bytecode (.class).
JVM executes the bytecode.

2. Java Basics
Variables:
 Variables store data values.
 int age = 20;
 double mark = 85.5;
 String name = "Subashree";
Data Types:
 int – Integer values.
 float – Decimal values.
 double – Large decimal precision.
 char – Single character.
 boolean – True or false.
 String – Text.
Operators:
 Arithmetic: +, -, *, /, %
 Relational: ==, !=, >, <
 Logical: &&, ||, !
Conditional Statements:
  int age = 20;

  if (age >= 18)
    System.out.println("Eligible");
  else
    System.out.println("Not Eligible");
Loops:
 Java supports:
  for loop
  while loop
  do-while loop
Example:
for(int i = 1; i <= 5; i++) {
    System.out.println(i);
}

3. Arrays and Strings
 Array: Stores multiple values of the same data type.
 
 int[] numbers = {10, 20, 30};

 for(int i = 0; i < 3; i++) {
    System.out.println(numbers[i]);
 }

String: Used to store text.
 String name = "Java";

 System.out.println(name.length());
 System.out.println(name.toUpperCase());

4. Logic-Building Programs

Addition of two numbers.
Check whether a number is even or odd.
Find the largest of three numbers.
Print multiplication tables.
Reverse a number.
Find the sum of array elements.
Check whether a string is a palindrome.