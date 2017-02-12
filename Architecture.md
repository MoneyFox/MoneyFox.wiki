# 3-Tier-Architecture
The Architecture is based on a simple three layer Architecture:
![]
(https://aspblogs.blob.core.windows.net/media/fredriknormen/WindowsLiveWriter/UsingWebServicesina3tierarchitecture_134F6/3tier_2.jpg)

Additionally there is a Foundation Project for things who are used accross the layers.

# Framework
We use [MvvmCross](https://github.com/MvvmCross/MvvmCross)as the foundation framework for the app. It handles things like dependency injection, [Navigation](https://github.com/MvvmCross/MvvmCross/wiki/ViewModel--to-ViewModel-navigation), [DataBinding](https://github.com/MvvmCross/MvvmCross/wiki/Databinding) for Android and IOS, Plugins and helps us with reuse code on as many platforms as possible.
There is a [Wiki](https://github.com/MvvmCross/MvvmCross/wiki) on the GitHub page with a lot of documentation.
