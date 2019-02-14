![Architecture](https://github.com/MoneyFox/MoneyFox/blob/master/Documentation/Images/moneyfox_architecture.png)

# Presentation Layer
Contains all the platform specific view code. Also it contains the MoneyFox.Presentation project with the Xamarin Forms pages which are used on several platforms.

# Service Layer
This Layer is supposed to prepare data for the presentation view. So it loads data from the database, either directly or via the business layer, and maps them to ViewModels for presentation. When changed data has to be saved it maps them back to entites and passed them either to the business layer or directly to the database.
In this layer we use the [GenericServices](https://github.com/JonPSmith/GenericServices) package. This saves a lot of time where we do not have to write simple CRUD operations again and again.

# Business Layer
Here we have to projects: The MoneyFox.BusinessLogic and the MoneyFox.BusinessDbAccess. The first project should only contain pure business logic. The second provides all the access from and to the database. That way we have all the database related code separated from the business logic which makes the business logic easier to test. Also it is easier to later optimize the database access code.

# Data Layer
The DataLayer contains the Entity classes, DbContext and all other database specific code.

# Foundation
The foundation floats over all layers. It contains things like custom exceptions and can be accessed by all projects but must not have a reference to one of the other.