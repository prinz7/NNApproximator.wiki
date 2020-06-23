### Add a new command line parameter

A few steps are needed to do in `Utilities/programoptions.h` and `Utilities/optionparser.cpp`:

1. Define a default value in the `Utilities::DefaultValues` namespace. This value is set if the user doesn't use the new command line parameter

2. Adapt `CLI_HELP_TEXT` with the new parameter and a short description

3. Add a new value to the `CLIParameters` enum

4. Adapt `CLIParameterMap` which maps the new parameter to the earlier defined enum value. An optional abbreviation maps to the same enum value

5. Add a new property for the parameter to the `ProgramOptions` class with the earlier defined default value

6. Add a new case in the switch statement in the `ParseCommandLineParameters` method for the earlier defined enum value. In case the user shall input additional values after the new parameter, don't forget to check if they exist and if they can be parsed to the wanted type. If the additional user input is invalid, return `std::nullopt` to cancel the parsing of the command line parameters

7. Optionally: Update the corresponding [wiki page](https://github.com/prinz7/NNApproximator/wiki/Overview-over-all-available-command-line-parameters)


After this steps, the new option value is available in the `Logic` and can be modified by the user via the command line interface at the start of the program.