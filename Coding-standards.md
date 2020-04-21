A coding standard gives a uniform appearance to the codes written by different engineers. It improves readability, and maintainability of the code and it reduces complexity also. It helps in code reuse and helps to detect error easily. It promotes sound programming practices and increases efficiency of the programmers. C# is about objects, classes, and class methods.There are some general standards that fluent C# writers follow to make it easier for the readers to understand the content of the code. These standards are as follows: 


**1. Casing**
Every language has its own set of casing standards, however, there are three casings generally accepted by C# standards:
* PascalCase: This is for class names, file names, namespace names, ALL method names, and public member names.
* CamelCase: This is used for member names that are not publicly accessible.
* UPPER_CASE: Mainly used for constants.
Following is an example of PascalCasing:
public class ClientActivity
{
    public void ClearStatistics()
    {
        //...
    }
    public void CalculateStatistics()
    {
        //...
    }
}


**2. Formatting**
Formatting conventions are used in C# just as another programming languages. Formatting has to do with line breaks, indentation, and spacing. True, the IDE will often help with formatting, but it doesn’t do everything for user.
* Indentation:
Indentation is a hotly contested issue in many languages. Should you use tabs or spaces? This post will not settle the argument. But it will establish that four is the proper number of spaces. Also, if you’re using tabs instead, the tab should be equal to four spaces. These are defaults in Visual Studio, and most IDEs have this preset for C#.
* Brackets:
In C#, brackets contain the scope of a namespace, class, interface, method, and the like. Brackets are major structural constructs and should always go on their own line. This SO post tries to rationalize it, but honestly, it’s just the common convention.
* Extra Lines:
One extra line is sufficient for separating methods or different sections of a class such as the list of member variables, constructors, and methods.


**3. Variables**
It not only saves a lot of redundancy, but it allows for more flexibility in the code. Basically, if you can already see the type based on the variable name, you’re good to go with var! Here are a few examples of var in practice:

var person = new Person(id);

var result = await _someApiClient.GetAsync(id, cancellationToken);

for(var i = 0; i < max; i++)
{
    // i is implicitly typed
}

var person = this.personFactory.GetOrCreate(id);


**4. Usage of Access Modifiers**
This helps in conveying the purposeful in the intent. Use protected internal to give access only to subclasses in the assembly. If the class is public and  to share a member with a subclass outside the assembly, make the member protected first. The following is an example: The classes are made to read certain file type
public FileReader
{
    protected virtual string Read(string location)
    {
        // read file and return result
    }
}


**5. Using Auto Properties**
An auto property creates a backing field for the coder; but can't be seen or accessed. If the coder don’t need control over the backing field, it does not need to be created. Instead, just use the auto property (the shortcut is “prop”) to save a lot of extra code. Following is an example of auto property:
public int Count { get; set; }


**6. Code File Organization**
You should only put one class, interface, struct, or enum in a single file. This makes the code base easier to navigate. For this same reason, code should be organized in folders within the projects.
A project is a collection of files that are related. The namespace should match the project name and the directory path it’s located in. For example, let’s say you have a project called Peoples and a Utilities directory (for, you know, utilities). A utility class to format names would look like this:

namespace Peoples.Utilities
{
    public class NameFormatter
    {
        public static string FormatName(Person person)
        {
            return $"{person.FamilyName}, {person.GivenName}";
        }
    }
}


**7. Declaring Variables**
Declare variables as close as possible to their use. Some languages work better when the variables are declared at the start of the function, but the C# compiler is not fussy. It’ll do the optimal thing no matter where the variable is placed. Put the variable close to its use so it has an easier time refactoring to the code. In fact, user IDE allows to highlight the section and right-click (or use Ctrl+.) to do some handy refactoring. If the variable is declared way up top, the refactoring will be overly complex or even downright impossible.

**8. "Using" is essential**
When you have a disposable type, there’s a great little construct built into the language: using. It calls Dispose when the program flow leaves the scope. Here’s an example:

using(var connection = _connectionFactory.Get())
using(var stream = connection.OpenStream())
{
    // use the connection and the stream
}
This example takes a little explanation. For one thing, most people don’t know you can stack the using statements like this. Another thing is when the program flow exits the brackets for any reason both the connection and the stream will be disposed of.

