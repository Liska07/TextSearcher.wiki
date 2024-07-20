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
           <add key="SearchText" value="example text" />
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
The application will display the results in the console, indicating which files contain the specified text. 

All resulting information is also duplicated in a file named `LogFile.txt` created in the application folder.