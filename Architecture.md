#Architecture
We use 4 Layers:

![Architecture](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=ArchitectureMoneyFox.xml#R3ZfBjpswEIafBqm9BRsS57jJbrd7WKlSVPXsmAGsNRgZZ0n69B3AJHEhUg%2Bkh5BDPP94sP35hzgB3RbHV8Or%2FF0noAKySI4BfQ4ICSO6wK9WOfUKi5yQGZm4ThdhJ3%2BDE4duB5lA7XW0WisrK18UuixBWE%2FjxujG75Zq5Y9a8QxGwk5wNVZ%2FycTmbhVkedG%2Fg8zyYeRwue4zey4%2BMqMPpRsvIDTtrj5d8OFebqF1zhPdXEn0JaBbo7XtW8VxC6plO2Dr677dyJ7nbaC0%2F1JA%2BoJPrg4wzLiblz0NLLAAsWOwaXJpYVdx0WYa3HnUclsojEJsplKprVbadHU0jdsP6rU1%2BgOuMsvuwowbHIyF480FhGcsaDfQBVhzwi5DQexIngYHubi57Fs00M6v9uzsUe68kp3vfeGFDYdsGh%2B9H76EA0vFJD7BYJ%2FOg48sqI8vHuOj4WqMj7IZ8EV3xBcDS6IpfIzs6VzuIzHz8JEJ95HFFL453Bff8eFlAsSk%2B%2FYsjtAk8%2BBjkY9vNcYXxvEYH1nOgG81wvf68w2FLz8Ut6k2RYuyAiFTKb6OyOKqrY%2FQR1XqEv7i6iSuZFZiKJASoL5pGUr88XlyiUImibq1Z7Ngj%2F2Hnkxhn3hnkhmosxH1zaGWJdT1QyOedPadEK9HiHdgPiUu8YEJE%2FofCQ%2Fn1CvEz9zyJyEezcdrnzKdOB%2FMRRnDy8G3y139u6AvfwA%3D)

Additionally there is a Foundation Project for things who are used accross the layers.

# MVVM
We make extensive use of the MvvmPattern through the whole application on all platforms. There are a lot of good explanations of this pattern, for example: https://www.codeproject.com/Articles/100175/Model-View-ViewModel-MVVM-Explained

# Framework
We use [MvvmCross](https://github.com/MvvmCross/MvvmCross)as the foundation framework for the app. It handles things like dependency injection, [Navigation](https://github.com/MvvmCross/MvvmCross/wiki/ViewModel--to-ViewModel-navigation), [DataBinding](https://github.com/MvvmCross/MvvmCross/wiki/Databinding) for Android and IOS, Plugins and helps us with reuse code on as many platforms as possible.
There is a [Wiki](https://github.com/MvvmCross/MvvmCross/wiki) on the GitHub page with a lot of documentation.

# Dependency Injection
Instead of the built in DI of MvvmCross we use [Autofac](https://github.com/autofac/Autofac) and hook it up to MvvmCross. This gives us a more mature DI since AutoFac offers a lot more features.

All dependencies are registered in modules in every layer of the application. The higher lever then register the modules of the layers below.
