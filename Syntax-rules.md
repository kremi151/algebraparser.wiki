The algebra parser parses an expression from the beginning to the end. The first number in the line will be taken first, the second number after, etc. The parser does not apply the priority rule for multiplication or division. The only priority rule applied are those for statements inside of brackets. Here are a few examples to clarify the syntax rules:


**x+2*x** will be parsed as **(x+2)*x**

**x+(2*x)** will be parsed correctly as **x+(2*x)**

**2+x^2** will be parsed as **(2+x)^2**

**2+(x^2)** will be parsed correctly as **2+(x^2)**

**3*8/x** will be parsed as **(3*8)/y**

**3*(8/x)** will be parsed correctly as **3*(8/x)**

**(3*x)/4+x** will be parsed as **((3*x)/4)+x**

**(4+x/7)-8/9** will be parsed as **(((4+x)/7)-8)/9**