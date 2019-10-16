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
using (StreamWriter stream = new StreamWriter(path)) creating a temporary object in between parenthesis. stream ould be anything photo, text, anything type of data.Stream = a flow of things  
{

}
}



