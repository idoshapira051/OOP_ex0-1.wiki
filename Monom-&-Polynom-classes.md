# Polynom & Monom classes 

Our classes represents Monoms and Polynoms as defined in Wikipedia. 

Monom  is an expression of the form a*x^b (a*xb) or ax^b (axb) when a is a real number and b is a non-negative integer. 

Polynom is a mathematical expression of one or more Monoms summed up together. 

Our program ignores spaces, for example “3*  x^2  “=”3*x^2”. 

In our program, we have many methods which can be applied on Monoms and Polynoms. 

# Monom class  
Every Monom object has a coefficient field represents a, and a power field represents b. 

### The main methods in this class are as follows: 

•	derivative 

•	add 

•	multiply 

•	toString - prints the Monom's logical value 

•	f(x) - returns the Monom's value within the given x 

•	isZero - checks whether the Monom's value is 0 

•	a constructor that builds a new Monom according to a string 
 
# Polynom class 

Polynom class implements the Polynom_able class. 

Every Polynom object has one field of arraylist<Monom> type represent the list of Monoms the Polynom has. The list is sorted by power values up to down. In case of tow Monoms with the same power value they combined to one Monom. 

### The main methods in this class are as follows: 

•	add- Polynom to a Polynom and Monom to a Polynom 

•	subtract  

•	multiply- by a Monom or a Polynom 

•	f(x) - returns the Polynom's value within the given x 

•	equals  

•	copy constructor 

•	derivative 

•	isZero - checks whether the Polynom's value is 0 

•	area – returns the area value between the Polynom graph and the x axis (only the areas which are above the X axis) 

•	root – returns the Polynom root between tow given Xs values. 

•	toString - prints the Polynom's logical value sorted by power values 

•	a constructor that builds a new Polynom according to a string 
 