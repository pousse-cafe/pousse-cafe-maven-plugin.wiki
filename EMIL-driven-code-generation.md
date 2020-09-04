# Introduction

[EMIL](https://github.com/pousse-cafe/pousse-cafe/wiki/Introduction-to-EMIL) was introduced in order to describe the processes implemented by a Pousse-Café implementation. When building such a process bottom-up, developers must

1. create the aggregates,
2. create the commands and events,
3. write the listeners.

This implies writing a lost of boiler plate code before being able to actually focus on the process itself.

By combining the use of EMIL and this plugin, a top-down approach is possible:

1. describe the process to implement using EMIL,
2. import the process using the plugin (this creates an implementation)
3. fill-in the gaps by adding attributes to commands, events and aggregates and implementing the listeners.

# Naming conventions

In order to perform properly, the plugin expects some naming conventions to be met:

- The classes for a given aggregate are all in (sub)packages of `basePackage.model.aggregateName` where `basePackage` is a valid package name and aggregateName is the all-lowercase version of the aggregate's name (e.g. `MyAggregate` gives `myaggregate`)
- The aggregate root class is named after the aggregate
- The aggregate identifier class is the aggregate name suffixed with `Id`
- The aggregate factory class is the aggregate name suffixed with `Factory`
- The aggregate repository class is the aggregate name suffixed with `Repository`
- The aggregate data access class is the aggregate name suffixed with `DataAccess`
- The aggregate root's attributes are put in an inner interface named `Attributes`
- Each command/event is an interface with the command/event's name
- Commands are put in `basePackage.commands`
- Events are put in `basePackage.model.events`
- Attributes interface implementation class is the aggregate name suffixed with `Attributes` and goes in the subpackage `adapters` of aggregate's package
- Commands implementation classes are named after the command name suffixed with `Data` and go in the package `basePackage.commands.adapters`
- Events implementation classes are named after the event name suffixed with `Data` and go in the package `basePackage.model.events.adapters`

# Create a new process

1. Write an EMIL description in a file (e.g. `MyProcess.emil`)
2. Import it with the following command executed at the root of your Maven project: `mvn import-process -DemilFile=MyProcess.emil -DbasePackage=my.project.package`

# Update an existing process

The easiest is to directly use `update-process` goal: `mvn update-process -DprocessName=MyProcess -DbasePackage=my.project.package`. This will launch a text editor so that you can directly edit the process to update. If any change is saved in the file, the new description is imported.

Above command is equivalent to:

1. Export an existing process in a file: `mvn export-process -DprocessName=MyProcess -DemilFile=MyProcess.emil`
2. Edit the generated file so that it matches your expectations
3. Import the file back to adapt your code: `mvn import-process -DemilFile=MyProcess.emil -DbasePackage=my.project.package`

# Code formatting

It is highly recommended to provide code formatting settings to the plugin so that generated code already complies with formatting rules designed by the team. To do so, use option `codeFormatterProfile` with the path to a valid [Eclipse JDT](https://www.eclipse.org/jdt/) code formatting profile file. The file can be directly exported using Eclipse:
- Go to main menu item Window
- Choose Preferences
- Go to section Java > Code Style > Formatter
- Choose the profile you want to export and click on Edit
- Click on Export

Note that if you export several profiles, only the first one will be taken into account.