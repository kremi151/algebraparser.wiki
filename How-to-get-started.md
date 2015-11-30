### How to get started

## Creating a basic parser

Here is a basic program to parse a mathematical expression from the input of the user:

		Scanner input = new Scanner(System.in);
		
		//Prompt the user to give us some input
		System.out.println("Enter a mathematical expression:");
		
		//Read the user input
		String expression = input.nextLine();
		
		//Create a new instance of the algebra parser
		AParser theParser = AParser.createBasicParser();
		
		//Convert the user input into an AObject using your parser
		AObject convertedExpression = theParser.parseAlgebra(expression);
		
		//Prints the parsed object to the console, for checking purposes
		System.out.println("Parsed expression: " + convertedExpression.getStringRepresentation());
		
		
		//Prompt the user to give us a value for x
		System.out.println("Enter the value for the variable:");
		
		double x = input.nextDouble();
		
		//Prints the result of your expression using the value of x
		System.out.println("Result: " + convertedExpression.getResult(x));

		

		//Prompt the user to give us another value for x
		System.out.println("Enter another value for the variable:");
		
		x = input.nextDouble();

		//Prints the result of your expression using another value of x
		System.out.println("Result: " + convertedExpression.getResult(x));
		
		input.close();		