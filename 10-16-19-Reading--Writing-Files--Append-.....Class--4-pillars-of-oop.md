static isn't an instance. Static creates just a normal/regular function. 
if a function is inside of a class its called a method.
1) Adding system.IO; (using System.IO;) adding this to the top of the file.
static void Main(string[] args)
{
ReadAllLines("../../myFile.txt")  this is the file path.

created a file called myFile.txt with the message.

2) created a method: 
static void ReadAllLines(string path)
{
string allLines = File.ReadAllText(path);
cwl(alllines);
}
Able to manipulate the file without changing the original file context
File.WriteAllText(path, "hello"); changes all the context in the file to "hello" if the file doesn't exist it will create one for you.

Append values: once done creating the method add it to the main method. AppendValues(filename)
append doesnt start on a new line, to fix that you add an empty string to the beginning of the newLines array.
static void AppendValues(string path)  


{
string [] newLines = {"I", "hello", "bye"};   adding an array of lines
File.AppendValues(path, newLines);

File.AppendAllText(path, "Also, blah blah blah");
}


hides methods 
#region Introduction
paste method codes that do the similar things here
#endregion

all files you open you should close them. Use a try, catch, finally. Inside the finally you'd put File.Close(); use using

Creating files: 'using' allows you to close the file that was open.
Static void CreateFile(string path)
{
string [] lines = {"this", "comes", "from", "a", "stream"};
using (StreamWriter stream = new StreamWriter(path)) creating a temporary object in between parenthesis. stream could be anything photo, text, anything type of data.Stream = a flow of things  
foreach(string line in lines)
{
stream.WriteLine(lines);   you can put anything in the stream.write.
}

}


Class: is used to connect the computer domain to the problem domain. Meant to represent something you have in the real world. Class is how to build a car. And the instance is building a specific car.  
An object is an instance of a class.
human amanda = new human();
Human is a class Amanda is an object. Human is just the concept. Not an int, string, array, etc..

4 Pillars of OOP:
- Abstraction
- Encapsulation 
- Inheritance 
- Polymorphism (most important one) (the other is put into place for polymorphism)

