This page provide the key documentation for TextSearcher, a console application that performs the following tasks:

1. Copies multiple text files from a source folder to a destination folder.
2. Searches for specified text within these copied files.
3. Displays the results in the console, indicating which files contain the specified text.

## Requirements
- .NET 8.0 Runtime. You can download it from [Microsoft .NET Downloads](https://dotnet.microsoft.com/download/dotnet/8.0).

## Installation
1. Download the latest release of TextSearcher from [GitHub Releases](https://github.com/Liska07/TextSearcher/releases).
2. Extract the downloaded archive.
3. Navigate to the extracted folder (this is your application folder).

## Application Configuration
**Note:** This step is optional; you can skip it and enter the data directly into the console application if you prefer.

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

<img src="https://github.com/user-attachments/assets/eeae091d-6847-4c98-a8c2-83e45de74559" alt="Dialog" width="600" />

### Output
Once the application has received information about the directories and the search text (either from the user or the configuration file), it will display the results in the console. The output includes:

- **Copying Process:** Details on the file copying process, including which files were successfully copied and any errors encountered.
- **Search Results:** Information about which files contain the specified text and any issues that occurred during the file reading process.

Additionally, the application provides a summary of the results in the console under the heading **Results summary**. This summary includes:

- **Total files copied:** The number of files that were successfully copied from the source to the destination directory.
- **Total files failed to copy:** The number of files that could not be copied due to errors. This entry appears only if there were errors during the copying process.
- **Total files containing the specified text:** The number of files where the specified search text was found.
- **Total files failed to read:** The number of files that could not be read, which may affect the search results. This entry appears only if there were errors during the file reading process.

This output helps you verify that the application is functioning correctly and provides insight into the processing of files and search operations. 

All resulting information is also duplicated in a file named `LogFile.txt` created in the application folder.

