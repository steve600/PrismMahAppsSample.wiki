Prism is a framework for building loosely coupled, maintainable and testable XAML applications in WPF. Prism provides an implementation of a collection of design patterns that are helpful in writing well structured and maintainable XAML applications, including MVVM, dependency injection, commands, EventAggregator, and others. Prism 6 is fully open source and the GitHub-Repository can be found here: [https://github.com/PrismLibrary/Prism](https://github.com/PrismLibrary/Prism). MahApps.Metro is a toolkit for creating metro-style WPF applications. It contains a lot of styles and templates for all common controls (like Button, Checkbox, Tabcontrol, ...). It's also full open source and the repository can be found here: [https://github.com/MahApps/MahApps.Metro](https://github.com/MahApps/MahApps.Metro)

The sample demonstrates the combination of these two great libraries. To create a PRISM solution the following tasks has to be performed: 

1. **Create a solution with a shell project**. In this task, you create the initial Visual Studio solution and add a WPF Application project that is the basis of solutions built using Prism Library. This project is known as the shell project.
2. **Set up the shell window**. In this task, you set up a window, the shell window, to host different user interface (UI) components in a decoupled way. The components normally came from the different modules that we will create later.
3. **Set up the application's bootstrapper**. In this task, you set up code that initializes the application. This is the main entry point for a PRISM based application

So let's start with the creation of the solution:

First, a standard WPF Application via Visual Studio is created. This looks as follows:

![Standard WPF-Application with Visual Studio](http://csharp-blog.de/wp-content/uploads/2015/09/PrismMahAppsSample_01.png)

In Prism applications the startup project or main project (the executable file) is often referred as Shell. The Shell project is the host application in which the individual modules are loaded. This Project defines the main Window of the application. This so named shell window is the top-level window of an application. This window is a place to host different UI components that exposes a way for itself to be dynamically populated by others (Prism-Modules), and it may also contain common UI elements, such as menus and toolbars. The shell window sets the overall appearance of the application.