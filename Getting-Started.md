To start developing you have to install two dependencies:

* SQLite Plugin
* Xamarin (optional)

## SQLite Plugin
You have to install SQlite via the Visual Studio Extensions.

Search in the "Tools - Extensions and Updates" in the Online Tab for SQLite and install the package "SQLite for Universal App Platform".

## OneDrive Backup
This is only required if you want to create or restore backups.
Please ensure that you register an app for the usage with OneDrive and add the ID in the OneDriveAuthenticator.
[Link](http://go.microsoft.com/fwlink/p/?LinkId=193157)

You then have to place your ID in the OneDriveAuthenticator Placeholder.

## Xamarin
If you don't have and don't wanna install Xamarin then you just have to unload the projects for Android and IOS. Also if you have an Indie subscription you won't be able to build these projects in Visual Studio, therefore unload  them there and build in Xamarin Studio.
As written in the Readme you can apply for an Xamarin Open Source License.