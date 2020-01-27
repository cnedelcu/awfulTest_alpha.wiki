
### the difference between **parameter** and **arguments**

_A parameter is a variable in a method definition. When a method is called, the arguments are the data you pass into the method's parameters._

```
public void MyMethod(string myParam) { }

...

string myArg1 = "this is my argument";
myClass.MyMethod(myArg1);
```
***
### **Don't repeat yourself (DRY, or sometimes do not repeat yourself)** is a principle of software development aimed at reducing repetition of software patterns, replacing it with abstractions or using data normalization to avoid redundancy

The DRY principle is stated as "Every piece of knowledge must have a single, unambiguous, authoritative representation within a system"

Violations of DRY are typically referred to as WET solutions, which is commonly taken to stand for "write every time", "write everything twice", "we enjoy typing" or "waste everyone's time". WET solutions are common in multi-tiered architectures where a developer may be tasked with, for example, adding a comment field on a form in a web application. The text string "comment" might be repeated in the label, the HTML tag, in a read function name, a private variable, database DDL, queries, and so on. A DRY approach eliminates that redundancy by using frameworks that reduce or eliminate all those editing tasks except the most important ones, leaving the extensibility of adding new knowledge variables in one place.

Advantages of keeping a DRY code (The Good)
Maintainability — Since you already defined logic that would do more stuff, when you need to update your code later, it would be easier to change the stuff in one logic, which then applies to every other applicable point
Readability — You can follow the codes easily
Reusability — You won't need to defines stuff more than once instead you will reuse the already written logic that perform the same operations
Cost — DRY coding approach saves you time and space
Testing — Unit testing is easier with DRY code. You won't need to define configuration and test function for every function but only the defined functions. So if you have a WET code, you will perform more unit tests
Disadvantage (The bad)
Over-dried code may not be easier to read because you will have to many logical callings to follow
You may need to think a lot when you’re implementing DRY code, especially if you’re not that familiar with them.

***

