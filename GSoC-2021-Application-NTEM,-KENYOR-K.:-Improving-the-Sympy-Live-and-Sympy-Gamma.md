Improving the Sympy Live and Sympy Gamma 

Content
Title: Improving the live sympy online editor and sympygamma.com
About Me
Personal Background
Programming Background
Proposal
Sympy Live
Side Examples
Interactive Code
Help and Introductive Examples
Themes (dark theme, light theme, user specified theme)
Automatic Suggestion
Gamma Sympy
Mathematical Input Board
Time and Milestone
After Google Summer of Code
Further Suggestions
Conclusion
Reference



About Me
Full name: Ntem, Kenyor Komommo
University: University of Uyo.
Faculty - Faculty of Engineering
Course: Computer Engineering
Email - nkenyor@gmail.com
Github Profile - NtemKenyor
Time zone - GMT +1


Personal Background
I am from Cross Rivers State in Nigeria. My love for programming made me break all limits to study Computer Engineering in the University. In my Secondary School days, I graduated as the best Science Student. I started python programming about 4 years ago. I am also a full stack developer (PHP, html, JavaScript, CSS).

Some of the courses in my academic curriculum include: Differential Equation I, ordinal Differential Equation II, Python, C++, ODE III, Linear Algebra, Statistics and lots more.
 
Programming Background
I started writing code on paper when I did not have a computer system, I love the entire concept of programming.

Today, I use a Linux PC with an Elementary OS. I use different kinds of code editors (e.g.: Sublime Text, Notepad qq, atom) but I like Vs.-Code better. I prefer Vs.-Code to others because of three properties.
1) The Terminal: Some Code editors do not have a terminal in-built in them
2) More Plugins: VS-Code has one of the widest range of plugins. Flutter, dart, react, python and many other plugins can be downloaded.
3) Advanced Setting Page: You can change items in your settings page to debug a new programming language and you can even set auto save based on seconds as while as change the theme.


I have been programming for more than 7 years, I have created different Web Apps, Mobile Apps and Repositories on GitHub:
Below are links to some of my live projects:

Website:
https://botsmarkets.com - An Automation Software
https://a1in1.com - A forum for different people Around the World
https://aauparts.com - An Ecommerce Website for buying spare parts.

Mobile Apps:
GLC Mobile App (currently on Testing)
Nuesa App (For a local community of Engineers)

Repositories on GitHub:
https://github.com/NtemKenyor/W_SPRINGER
A water delivery system that helps to send water to different parts of my local community. This Repository was submitted during Google Solution Challenge.
https://github.com/NtemKenyor/Flutter-clock
one of the clocks I made while competing in the flutter Clock Challenge.

I participated in Google hash Code and Google Jam code. It was indeed a great learning experience. I qualified for round 1 in Google Code Jam. I have also participated in competitions like Flutter Clock Challenge.


Python is one of the few dynamic languages that has a different loop structure and an excellent implementation of code.
I have used python to create very interesting Computer Programs. I built Bots with selenium in Python, I built web crawlers and social media bots with python. I like the fact that python is easier to understand and it is more readable than many high level languages like c++, java, php, etc. I have used Numpy, Scipy to perform calculations and many other python libraries but I feel sympy is more advanced and interesting.

I have read and used the sympy documentation. One of the features that interest me the most is the ability of the solveset method to solve different mathematical problems. Like Logarithms, indices, inequalities, simultaneous equations, trigonometric, quadratic equations and lots more. 

Example:
--Solving a Quadratic problem with solveset
>>> from sympy import *
>>> x = symbols('x')
>>> x = solveset(x**2 - 5*x + 6 )
>>> print(x)
FiniteSet(2, 3)





I have also read about the solve method but I believe the solveset is more stable. Other methods like the sympify and simplify really catch my attention.
-- Simplifying an equation..
>>> from sympy import *
>>> x = symbols('x')
>>> x = simplify((x**5 + 6) - (x**5 - 3))
>>> print(x)
9

I am familiar with Git and Github. I have made some pull requests within this short time on sympy.
https://github.com/sympy/sympy/pull/21229 

I have also joined the mailing list of Sympy and I have joined Sympy on  gitter.im for better connection with other developers.


Proposal
Aim: The Aim of this proposal is to improve the functionality as well as the design of the Live sympy Editor. This proposal also looks for better input methods for the Gamma Sympy.
Motivation: My love for VS-Code is a great inspiration for choosing this idea. I feel that The Live Sympy Editor can be improved to a level where all sympy programmers enjoy and prefer using it over other code editors.
The Programming Languages used in this proposal include: HTML5, CSS3, PHP, JavaScript, JQuery, Ajax and Python.


Sympy Live:
Themes (dark theme, light theme, user specified theme)
People love different colors and people interpret colors differently. Some parts of the world believe that red is a divine color while others believe that red means danger. Most programmers like a dark development interface like sublime text. Others like a bright, shining environment like notepad++. Let’s make them select between themes in Sympy Live. Just a button to switch the Editor Theme and Colors. 
However on the sympy Editor Setting’s page, there would be more details about setting a user specified theme by choosing two colors. This would make our users much more comfortable and they can have fun.

Little Js Code Implementation
document.getElementById("theme").style.color = "white";
$(".theme_holder").css("color", "#000");

Side Examples

Like the text editors on our PC, files are opened by clicking the items on the left side bar. What if in Sympy Live Editor, we had live examples that on click can be appended to your code.
This approach would really increase the learning curve of Sympy especially for programmers who are beginners or who would be using the Sympy Live Editor.
If the programmer feels he/she does not need a sidebar of instructions and examples, the user can easily click close(x) or remove (Hide) the Live Examples navigation bar. 

Full Screen Mode
Most programmers want to see only their code and nothing else on their screen. With a click on a full screen button, all side bars and navigation bars would disappear. Giving the user a feeling of an offline Text Editor.
Some Code Implementation
Pure Js

function main_full(){
document.getElementById("side_bar").style.display = "none";
elem = document.getElementById("main_editor")
	elem.style.display = "block";
}

JQuery
$('.side_bar).fadeOut();
$('.full_screen').fadeIn(3000);


Help and Introductive Examples
When a user visits the Sympy Live Editor, It is appropriate to show him some guide. Many Software’s use an everyday-tips pop-up. This tips or hints would make the user updated with current changes and it would make the user understand more about the Sympy Software. It would also make the user interested in using new features implemented by the development team.
We can always use this approach to make system users understand the use of a new feature in the site or from the documentary. I got this idea while using the Android Editor (Android Studio).
I have learnt a lot from the “Today’s hint” in Android Studio. So as not to bug the user, the user can put-off (Disable) tip’s pop-up from the settings page.

Automatic Suggestion and Completion

Many people program in different languages (e.g. C++, C, FORTRAN, PHP, Python and lots more) and the syntax are all different. The most complicated part is that most libraries and frameworks have their own methods, classes and in some cases new syntax.
The “automatic suggestion and completion” feature is very important. My idea is to use JavaScript to read from a Json file containing all sympy methods making the sympy editor capable of suggesting methods to the user even if the user is offline.

Gamma Sympy
Mathematical Input Board

Many People do not know the names of equations or the topics the equations fall under.
For Instance, many people do not know that x2 + 2x + 5 is a quadratic equation. So it would be a great task asking them to choose from a list of mathematical topics (Logarithms, Trigonometric, Polynomials, Sets …)

Let’s make an onscreen input board consisting of all mathematics operations and symbols. We can call it the “MIB-Mathematical input board”. With this board, people just need to duplicate (enter) the equation that they can see on their notes by pressing or clicking the relevant symbols. Similar to using a Calculator.
At the end of the operation, if the user presses the Answer button, the sympy script is activated, the Answer is calculated and displayed.
The present input method in Sympy Gamma should/may not be discarded, however, the user would be able to switch from one mode to the other.


Time and Milestones 
At the start of Google Summer of code, I joined the mailing list of three companies including Sympy. After going through the documentation of Sympy, “I really liked sympy”. I would focus fully on developing for Sympy. I would be sending only one proposal and that would be this one. I would be spending the entire summer working for Sympy if my proposal is accepted.
I would not be travelling during this summer period. I can deliver 30 – 60 working hours weekly to Sympy. I would start coding immediately after the bonding period. Also, I would be making a pull request every two weeks.

Phase 1 – Sympy Live Editor
Week 1 and Week 2:
I plan to put-in all my strength at the very beginning, I would not be in a hurry to make a pull request or push to GitHub. I would implement the idea locally and have people test it before I would push it online.
I plan to use 14 days to achieve this functionality. However as the development of Sympy Continues, The Side examples would need to be updated from time to time.
I would be using html and css within the very first 3 days and before the end of the first week I would have added some JavaScript Functionality. I would use the next week to debug, test and make fixes before pushing.

Week 3
Full Screen Mode:
This task is not as difficult as the previous one. I would use a week to implement the full screen mode and it would use a toggle button.
I would be using HTML5, CSS3 and JavaScript to achieve this.

Week 4 and Week 5
I would achieve two functions within week4 and week5. I would add help and introductive examples and the auto-suggestion and completion system.
I would create a database of introductive example from the development notes and the Sympy documentary and I would choose at random from the database the message to display to the end-user. I would use HTML5, CSS, JAVASCRIPT, JQuery, PHP, and PYTHON.


Phase 2 – Sympy Gamma
Week 6, Week 7 and Week 8
This is a very technical part and I would need time to try new methods and techniques. I would use HTML5, CSS3 to make the input board design. I would get the inputs with JavaScript and I would make the conversion to the necessary Sympy Command. I would use JavaScript to display the results with AJAX and JQUERY

function get_entire_comments(post_id){
	$(post_output).text("Loading");
	$.post("backend/get_answers.php", {
		post_id: selected_post_id,
		key: "gjhtiidsimi09403jfjkdknf"
	},
		function(data, status){
			$("#post"+selected_post_id).focus();
			$(post_output).html(data);
		});
}



After Google Summer of Code
I would continue to contribute to Sympy. I plan to use Sympy in one of my Flutter Apps. I would also tell my friends and colleagues about my “developer experience” with Sympy.


Further Suggestion
Please Note: the ideas below are personal contributions I plan to make to sympy after this summer.

Binary
Binary is a very important part in symbolic mathematics and it is the foundation of modern computer studies. However, It is not fully covered in Sympy.
I would love to contribute in the future as to improve binary operations and the number base systems at large.

Logic diagrams, equations, methods.
X = A.B       and([A, B])

 X = A.B       or([A, B])

Given the equation : (A+B+C)(A+B) 
binary.simplify((A+B+C)(A+B)) = A + B + CA + CB

Conclusion and Appreciation
I would not fail to appreciate the works and contributions of Amit Kumar, Email: dtu.amit@gmail.com for the dedication and selfless service to the improvement of Sympy. Indeed, You are a mentor.

Reference

https://github.com/sympy/sympy/wiki/GSoC-Application-Template
https://github.com/sympy/sympy/wiki/GSoC-Ideas#sympy-live-and-sympy-gamma-on-google-app-engine

https://developer.android.com/studio
