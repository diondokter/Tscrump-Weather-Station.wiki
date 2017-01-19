# Software Tool Chain


### Visual Studio
Microsoft Visual Studio is an integrated development environment (IDE) from Microsoft. It is used to develop computer programs for Microsoft Windows, as well as web sites, web applications and web services. Visual Studio uses Microsoft software development platforms such as Windows API, Windows Forms, Windows Presentation Foundation, Windows Store and Microsoft Silverlight. It can produce both native code and managed code.

Visual Studio includes a code editor supporting IntelliSense (the code completion component) as well as code refactoring. The integrated debugger works both as a source-level debugger and a machine-level debugger. Other built-in tools include a forms designer for building GUI applications, web designer, class designer, and database schema designer. It accepts plug-ins that enhance the functionality at almost every level—including adding support for source-control systems (like Subversion) and adding new toolsets like editors and visual designers for domain-specific languages or toolsets for other aspects of the software development lifecycle (like the Team Foundation Server client: Team Explorer).

Visual Studio supports different programming languages and allows the code editor and debugger to support (to varying degrees) nearly any programming language, provided a language-specific service exists. Built-in languages include C,[8] C++ and C++/CLI (via Visual C++), VB.NET (via Visual Basic .NET), C# (via Visual C#), and F# (as of Visual Studio 2010[9]). Support for other languages such as Python, Ruby, Node.js, and M among others is available via language services installed separately. It also supports XML/XSLT, HTML/XHTML, JavaScript and CSS.

In this project **Visual Studio** is used to program the Windows application as well as the android app, for more information [click here.](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Project-Structure#xamarin-app)

### Intellij IDEA
IntelliJ IDEA is a Java integrated development environment (IDE) for developing computer software. It is developed by JetBrains (formerly known as IntelliJ), and is available as an Apache 2 Licensed community edition, and in a proprietary commercial edition. Both can be used for commercial development.

Features
Version 12.1 includes support for Java 8, UI designer for Android development, Play 2.0 and Scala.

Coding assistance
The IDE provides certain features like code completion by analyzing the context, code navigation where one can jump to a class or declaration in the code directly, code refactoring and providing options to fix inconsistencies via suggestions.

Built in tools and integration
The IDE provides for integration with build/packaging tools like grunt, bower, gradle, and SBT. It supports version control systems like GIT, Mercurial, Perforce, and SVN. Databases like Microsoft SQL Server, ORACLE, PostgreSQL, and MySQL can be accessed directly from the IDE.

Plugin ecosystem
IntelliJ supports plugins through which one can add additional functionality to the IDE. One can download and install plugins either from IntelliJ's plugin repository website or through IDE's inbuilt plugin search and install feature. Currently IntelliJ IDEA Community edition has 1495 plugins available, where as the Ultimate edition has 1626 plugins available.

During this Project Intellij IDEA was used to program the back-end software in java. For more information on that you can [click here.](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Project-Structure#java-app)

### Notepad++
Notepad++ is a text editor and source code editor. During the project Notepad++ was used to program the website, [click here](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Project-Structure#website) for more information.

### Arduino IDE
The Arduino Integrated Development Environment - or Arduino Software (IDE) - contains a text editor for writing code, a message area, a text console, a toolbar with buttons for common functions and a series of menus. It connects to the Arduino and Genuino hardware to upload programs and communicate with them.

### Github
GitHub is a web-based Git repository hosting service. It offers all of the distributed version control and source code management (SCM) functionality of Git as well as adding its own features. It provides access control and several collaboration features such as bug tracking, feature requests, task management, and wikis for every project.

GitHub offers both plans for private repositories, and free repositories on the same account which are commonly used to host open-source software projects. As of April 2016, GitHub reports having more than 14 million users and more than 35 million repositories, making it the largest host of source code in the world.

During this project github was used to manage the code used in this project as well as making this Wiki.


### Trello
Trello is a web-based project management application originally made by Fog Creek Software in 2011. Trello has a variety of work and personal uses including real estate management, software project management, school bulletin boards, lesson planning, and law office case management.
 
Projects are represented by boards, which contain lists (corresponding to task lists). Lists contain cards (corresponding to tasks). Cards are supposed to progress from one list to the next (via drag-and-drop), for instance mirroring the flow of a feature from idea to implementation. Users can be assigned to cards. Users and boards can be grouped into organizations.

Trello is used by the team as their scrum board, since it easily allows users to see what tasks need to be done, who needs to do them, and it allows users to easily move cards to another list, once their task is finished.

## Build Automation Tool

### Apache Maven
Maven is a build automation tool used primarily for Java projects.
Maven addresses two aspects of building software: first, it describes how software is built, and second, it describes its dependencies. Contrary to preceding tools like Apache Ant, it uses conventions for the build procedure, and only exceptions need to be written down. An XML file describes the software project being built, its dependencies on other external modules and components, the build order, directories, and required plug-ins. It comes with pre-defined targets for performing certain well-defined tasks such as compilation of code and its packaging.

Maven dynamically downloads Java libraries and Maven plug-ins from one or more repositories such as the Maven 2 Central Repository, and stores them in a local cache. This local cache of downloaded artifacts can also be updated with artifacts created by local projects. Public repositories can also be updated.

During this project Maven was used to download and build the PahoMQTT library and MySQL-connecter library voor java.




# Coding styles

The Java programmers in the project made use of the Google Java codestyle. For checking the coding style the java programmers installed the code style in Intellij.

The C# code mostly follows the standard coding conventions except for the fact that fields and local variables use PascalCasing. The C# programmer believes this is better because it prevents lazy variable names and is easier to type.


# Code reviewing
During the project if somebody was done with his code, then it would be pushed to the master branch and be checked by another project member. If the check was successful and no errors or weird functions or names were found the submitted code will be merged.

The conventions for the code reviewing were as follows:
* Only check that what is written by your own team.
* Check for weird function- or variable names.
* Look for the overall structure used for the program for if this makes sense.
* Look for correct use of the used coding style.

The team assumes that all code imported from other projects or templates are already correct and don't need to be checked again, this is thus why the team only checks own written code from the project members.


# Software Design Patterns

### The singleton design pattern
The singleton pattern is a software design pattern that restricts the instantiation of a class to one object. This is useful when exactly one object is needed to coordinate actions across the system. The concept is sometimes generalized to systems that operate more efficiently when only one object exists, or that restrict the instantiation to a certain number of objects. The term comes from the mathematical concept of a singleton.

During this project the singleton was used to make one DBmanager object that connects to MySQL.

### Model–view–controller (MVC) 
Model–view–controller (MVC) is a **software design pattern** for implementing user interfaces on computers. It divides a given software application into three interconnected parts, so as to separate internal representations of information from the ways that information is presented to or accepted from the user.

#### Components
A typical collaboration of the MVC components.
The central component of MVC, the model, captures the behavior of the application in terms of its problem domain, independent of the user interface.

* The model directly manages the data, logic, and rules of the application.
* A view can be any output representation of information, such as a chart or a diagram. Multiple views of the same information are possible, such as a bar chart for management and a tabular view for accountants.
* The third part, the controller, accepts input and converts it to commands for the model or view.

#### Interactions

In addition to dividing the application into three kinds of components, the model–view–controller design defines the interactions between them.

* A model stores data that is retrieved according to commands from the controller and displayed in the view.
* A view generates new output to the user based on changes in the model.
* A controller can send commands to the model to update the model's state (e.g., editing a document). It can also send commands to its associated view to change the view's presentation of the model (e.g., scrolling through a document).

![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/500px-MVC-Process.svg.png)

During this project MVC design pattern was used to implement the java GUI. [Click here](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Project-Structure#java-app) for more information.