[java doc](file:///C:/Users/idsha/eclipse-workspace/OPP_ex0-1/doc/index.html)

# Complex function

Our class represents an object called complex function which defined as follows:

Left field- type function which means it could be a Polynom, a Monom or a complex function as well.

Right field- type function which means it could be a Polynom, a Monom or a complex function as well.

Op- type operation -Enum that could be one of the following only- 

* Plus- addition

* Times- multiplication

* Divid- division

* Max- gets the maximum between left side value and right side value

* Min- gets the minimum between left side value and right side value

* Comp- Function composition 

* None- gets the left side value only

* Error- technically is a valid operation but cannot but applied on a complex function -throws exception.





## Methods that can be applied on complex function:

cf is a complex function object, f is a function, x is a double, s is a String
and obj is an object in this example:

* cf.f(x)- returns the complex function's value within the given x
according to the operations as defined above.

* cf.mul/comp/div/etc.(f)- builds a new complex function which it's
left side is cf old structure, it's right side is f's copy and it's operation
is the operation specified. cf now points this new Complex
function created.

* cf.toString – returns a string represents the complex function
structure from top to bottum and left to right.

* cf.initFromString(s)-returns a pointer to the function the string
represents- could be a complex function or a polynom. monom is not an option since every monom is a polynom.
cf is not affected by this action.

* cf.copy- deep copy. returns a pointer to a logically similar complex function as cf.

* cf.equals(obj)- in case obj is a function, cf is logically compered to
obj (suppose to return true if equal for every value in the X axis,
false otherwise).
this method is very tricky since we cannot check every value in the
scale.
in our program we decided to check 10 random ranges in addition to
the range (-2,2).
our method allows 2 unequal values to cover cases of holes in one function which is being compared to an equal but continues function, for example (x) and (x^2/x) are equal in our method.
This compare can of course fail since we don't check every value.
Statistically it has high odds to succeed but not 100% of the time.

## constructures

we have some constuctures which gets different parameters and creat complex function accordingly.
* string , function1, function2- the string represents the operation, if not spelled right throws exception. function1's copy becomes the left and function2's copy becomes the right.

* operation, function1, function2- operation becomes the main operation between left and right. function1's copy becomes the left and function2's copy becomes the right.
 
* function- function's copy becomes the left, right gets null, and the operation becomes none. 
