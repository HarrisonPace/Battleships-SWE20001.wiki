The following C# Style Guide largely follows Microsoft Visual Studio's C# Style Guide, which can be found here: https://msdn.microsoft.com/en-us/library/ff926074.aspx

## Code Blocks

Personally, I don't particularly like Microsoft's default setting when it comes to code blocks, which suggests reserving a new line for both open and close curly brackets - {} .  
For example:

    if (defaultStyle)
    {
        Console.WriteLine("This is the default.");
    } 
 
I think this style is much neater:
  
    if (preferredStyle) {
    
        Console.WriteLine("This is the preferred.");
    } 
  
This method maintains that the opening curly bracket be placed on the same line as the relevant statement, and is followed by an empty line to maintain readability. This is style this project will follow.  

## Naming Conventions

Global variables must use all caps with underscores separating multi-word names. 
 
    const VALUE_OF_GLOBAL = 9999;

General variables must use camelCase.  

    var myString = "thisIsCamelCase";

## Class Definitions

Private variable names must be declared with an underscore preceding the variable name:

    private int _minutes;

Get and Set properties should be declared (where possible) with get/set code blocks each on their own, single line:

    public Color Color {
	    get { return _color; }
	    set { _color = value; } 
    }


## Functions vs Expressions Parentheses

When declaring a function, no whitespace is to come before the parentheses following a function name:  

    public string myFunction(string user) {
    
        Console.WriteLine("Don't use a space when calling or declaring functions, " + user);
    }

When declaring expressions and loops on the other hand, a space before parentheses is preferred: 

    if (spaceBeforeExpression) {
    
        Console.WriteLine("You done did real good, friend.");
    }

## Layout Conventions

As per the Microsoft style guide, code layout convention will adhere to a few simple rules:  
* Four character indentation
* Tabs saved as spaces
* Write only one statement per line
* Write only one declaration per line
* Add at least one blank line between method definitions and property definitions
* Use parentheses to make expressions as clear as possible
