# 3-Tier-Architecture
The Architecture is based on a simple three layer Architecture:
![]
(https://aspblogs.blob.core.windows.net/media/fredriknormen/WindowsLiveWriter/UsingWebServicesina3tierarchitecture_134F6/3tier_2.jpg)

Additionally there is a Foundation Project for things who are used accross the layers.

# MVVM
We make extensive use of the MvvmPattern through the whole application on all platforms. There are a lot of good explanations of this pattern, for example: https://www.codeproject.com/Articles/100175/Model-View-ViewModel-MVVM-Explained

# Framework
We use [MvvmCross](https://github.com/MvvmCross/MvvmCross)as the foundation framework for the app. It handles things like dependency injection, [Navigation](https://github.com/MvvmCross/MvvmCross/wiki/ViewModel--to-ViewModel-navigation), [DataBinding](https://github.com/MvvmCross/MvvmCross/wiki/Databinding) for Android and IOS, Plugins and helps us with reuse code on as many platforms as possible.
There is a [Wiki](https://github.com/MvvmCross/MvvmCross/wiki) on the GitHub page with a lot of documentation.

# Dependency Injection
Instead of the built in DI of MvvmCross we use [Autofac](https://github.com/autofac/Autofac) and hook it up to MvvmCross. This gives us a more mature DI since AutoFac offers a lot more features.

All dependencies are registered in modules in every layer of the application. The higher lever then register the modules of the layers below.

# Mapping between Entity and Business Objects
We have to types of Models. First there are Entities who are responsible to describe the database in a code first manner. Second there are the Business Objects who are used to work with in the application and to display information on the UI. Between the DataAccess Layer and the Business Layer there is a mapping done via [AutoMapper](https://github.com/AutoMapper/AutoMapper) from one to another.
The mapping rules are defined in the DataAccessModule.cs. This ensures that they are available once the application is started and all dependencies are available.