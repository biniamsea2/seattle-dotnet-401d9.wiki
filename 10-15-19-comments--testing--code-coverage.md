review front row on 10/15/19 around the 1.15 min mark for walk through of unit testing.


the purpose of the throw allows us to throw a personal error while still logging the actual error.
If you hover over you can see the exception. For example if you hover over Convert.ToInt32 it will show the exceptions: formatexception and overflowException throw one of these into a catch.

you can create new branches from visual studio at the bottom of the github extension. You can add a folder then add a readme file inside the folder. Same with .gitignore.
if you hit the pencil you can acp. If you hit the 1 next to the pencil it will push to your github. 

three slashes creates a summary comment. Add this above the method explaining what the method is doing. It creates a new param every time so make sure to add a new param if there is one, or do the summary comment last. This summary is used in every file, so whenever you use that method and hover over it, it shows the summary comment.

Testing: to make sure it works the same as our expected results. Different testing types(unit testing,)
test driven development:write our test then code (test as we code). (Red, Green, Refactor) Red = your test has failed (the only thing you can do is make your test pass), Green = two options (refactor the test, or write a new test, usually focusing on one test) Refactor = refactor either the code or the test.

Code coverage: test how much of your code is being tested. 50% code coverage is only testing 50% of your code.

right click on solution hit add new project, type xunit and select the first one, call it whatever you want, ex: fizzBuzzTests. Next you have to link the two, the code and the test, right click on fizzbuzz test, click on something then click ok. If you view the fizzbuzz folder and see the file underneath it then that means it has linked correctly. This is when we need to make our class public (the very first class at the top of your code file) then in your test file you need to add "using static the name of your program.program"

The method name for test should be what we are testing. 
arrange (setting the stage), act(actual checking), assert 
Assert.Equal("Biniam", "john"); does biniam = john. No so the test will fail. It will take the first parameter and see if it equals the second parameter. 

[Theory] method must have test data and parameters.
[InlineData(3)]
