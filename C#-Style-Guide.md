The following C# Style Guide largely follows Microsoft Visual Studio's C# Style Guide, which can be found here: https://msdn.microsoft.com/en-us/library/ff926074.aspx

### Code Blocks

Personally, I don't particularly like Microsoft's default setting when it comes to code blocks, which suggests reserving a new line for both open and close curly brackets - {} .  
For example:

    if (defaultStyle)
    {
        Console.WriteLine("This is the default.");
    } .
 
I think this style is much neater:
  
    if (preferredStyle) {
    
        Console.WriteLine("This is the preferred.");
    } . 
