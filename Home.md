This page provides the key documentation for **TextSearcher**, a console application that performs the following tasks:

1. Copies multiple text files from a source folder to a destination folder.
2. Searches for specified text within the files.
3. Displays the results in the console, indicating which files contain the specified text.

## Requirements
- .NET 8.0 Runtime. You can download it from [Microsoft .NET Downloads](https://dotnet.microsoft.com/download/dotnet/8.0).

## Installation
1. Download the latest release of TextSearcher from [GitHub Releases](https://github.com/Liska07/TextSearcher/releases).
2. Extract the downloaded archive.
3. Navigate to the extracted folder (this is your application folder).

## Application Configuration
**Note:** This step is optional; you can skip it and enter the data directly into the console application if you prefer. However, using a centralized configuration file simplifies settings management, reduces the likelihood of errors, and facilitates process automation, making the application more efficient and convenient to use.

1. Open the `TextSearcher.dll.config` file in the application folder.
2. Modify the settings in the `value` attributes according to your needs:
   - **SourceDirectory**: Enter the path to the directory where the text files are located.
   - **DestinationDirectory**: Enter the path to the directory where you want to copy the text files.
   - **SearchText**: Enter the text you want to search for within the files.
   - **CaseSensitive**: Enter `true` if you want the search to be case-sensitive. By default, `false` is used if this setting is not specified.

   Here is how your updated configuration might look:
   ```xml
   <?xml version="1.0" encoding="utf-8" ?>
   <configuration>
       <appSettings>
           <add key="SourceDirectory" value="C:\Source" />
           <add key="DestinationDirectory" value="C:\Destination" />
           <add key="SearchText" value="example" />
           <add key="CaseSensitive" value="false" />
       </appSettings>
   </configuration>

3. Save the changes.

## Running the Application
1. Navigate to the application folder where `TextSearcher.exe` is located.
2. Double-click on the `TextSearcher.exe` file to run the application.

### Interactive Mode
When you run the application, it will prompt you to enter the necessary information if it is not provided in the configuration file:
- **Please enter the path to the source folder:** Specify the path to the directory where the text files are located.
- **Please enter the path to the destination folder:** Specify the path to the directory where you want to copy the text files.
- **Please enter the text for searching:** Specify the text you want to search for within the files.

Here is how your dialog might look with emphasized user’s answers:

<img src="https://github.com/user-attachments/assets/eeae091d-6847-4c98-a8c2-83e45de74559" alt="Dialog" width="570" />

_Fig. 1: Example of user interaction with emphasized answers_

### Output

The application categorizes the output messages into three types:

- **INFO:** General information about the application's operations.
- **WARN:** Warnings about important issues that require attention. 
- **ERROR:** Errors that may affect the completeness of the search results or impact the application's functionality.

Once the application has received information about the directories and the search text (either from the user or the configuration file), it will display the results in the console. The output includes:

- **Copying process:** Details on the file copying process, including which files were successfully copied and any errors encountered.
- **Searching process:** Information about which files contain the specified text and any issues that occurred during the file reading process.

Below are examples of how the output might look:

<img src="https://github.com/user-attachments/assets/211ac4c2-cdb2-41b3-b379-62f1b4d3868a" alt="Output" width="500" />

_Fig. 2: Example of output without errors_

<img src="https://github.com/user-attachments/assets/a857dcde-d183-452d-980c-e35dc832b9b8" alt="OutputWithError" width="560" />

_Fig. 3: Example of output with errors_

Additionally, the application provides a summary of the results in the console under the heading **Results summary**. This summary includes:

- **Total files copied:** The number of files that were successfully copied from the source to the destination directory.
- **Total files failed to copy:** The number of files that could not be copied due to errors. This entry appears only if there were errors during the copying process.
- **Total files containing the specified text:** The number of files where the specified search text was found.
- **Total files failed to read:** The number of files that could not be read, which may affect the search results. This entry appears only if there were errors during the file reading process.

Below are examples of how **Results summary** might look:

<img src="https://github.com/user-attachments/assets/5d4425f1-38b8-403c-b8ad-c3616ae432a0" alt="ResultsSummary" width="460" />

_Fig. 4: Example of Results summary without errors_

<img src="https://github.com/user-attachments/assets/694a5bb0-ace6-4533-b576-a735dd94ab31" alt="ResultsSummaryWithError" width="460" />

_Fig. 5: Example of Results summary with errors_

This output helps you verify that the application is functioning correctly and provides insight into the processing of files and search operations. 

All resulting information is also duplicated in a file named `LogFile.txt` created in the application folder after the first run of the application.

## Errors and Issues
* **Application Does Not Start**

If the application fails to start, ensure that .NET 8.0 is installed on your system. Verify the installation by checking your system’s installed programs or by running the command `dotnet --list-sdks` in your terminal or command prompt to confirm that .NET 8.0 is listed.

* **Non-Existent Directories in the Configuration File** 

If the directories specified in the configuration file do not exist, the application will display an error message similar to: _"The directory 'C:\WrongDirectory' specified for 'SourceDirectory' in the 'App.config' file does not exist."_ The application will then prompt you to provide a valid path.

* **User Specifies a Non-Existent Directory** 

If the user provides a path to a directory that does not exist, the application will display an error message similar to: _"The specified source directory does not exist. Please try again (or enter 'Q' to quit)."_ The application will then prompt the user to provide a valid directory path or exit the program by entering 'Q'.

* **Source Directory Contains No Text Files** 

If the specified source directory, whether provided by the user or defined in the configuration file, does not contain any text files, the application will display the following error message: _"No text files found in the source directory for copying."_ The application will then exit.

* **Source and Destination Directories Are the Same**

If the source and destination directories are the same, whether specified by the user or defined in the configuration file, the application will display the following error message: _"The destination directory cannot be the same as the source directory."_ The application will then exit.

* **Errors Occurred During File Copying/Reading** 

If errors arise during the file copying or reading processes, the application will display an error message. This information will also be reflected in the Results Summary.

