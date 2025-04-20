# Laboratory Report for Lab 10 of BAE305 Spring 2025
## Lab 10 - Python and AI
- 4/9/2025
- Jacob Crabtree and Rianna Mueller
## Project Summary
In this lab, we are going to use an LLM AI software to create functions that search a water quality database in a file downloaded from canvas. We will then use the response to create code and an app that is capable of searching and mapping multiple databases. We will locate the data, re-organize it, and display the data in a straightforward, understandable manner. 

## Materials and Equipment

- A Computer with internet access
- A Python compiler and IDE like Anaconda Cloud or Google Colab


## Methods

Step 1: Open canvas and download the station.csv file. Save the file to computer and open in excel to examine the headers and information types.

Step 2: Open GitHub codespaces. Access Gemini AI in another tab and input the prompt to create a Python function to sort and filter data of water quality measurement sites and displays site locations without repetition. Input code into codespaces to see if the code works. Once complete, then prompt AI to create a map that pinpoints locations of all stations. Input this code into the codespace.

Step 3: Download the narrowresult.csv file from canvas. Save the file to computer and open in excel to examine the headers and information types. 

Step 4: Using Gemini again, generate a Python function access the database to again sort and filter through the data for water quality characteristics, and plot the results. The x axis should represent time, and the y axis represents the measured values. Once ensuring this code runs, prompt Gemini again to allow two characteristics to be asked for at the same time. Input this code into the codespace.

Step 5: Open GitHub and create a new public repository for the streamlit app. Within the repository, create an empty file named streamlit_app.py within the main branch. Commit changes.

Step 6: Go to streamlink.io and link GitHub account. Within the portal, click create app in the top right corner. Select deploy a public app from GitHub, then choose the repository, and after, choosing the main branch and selecting the file just created as the main path. Modify the app name within the URL field. Click deploy. 

Step 7: Click the edit button. The codespace takes a moment to be created. Once created, use Gemini to create a compilation of part 1 and 2, with the user being allowed to select a contaminant, dates for the contaminant scanning, as well as defining a range of values (concentration, percent, etc.). Input the code within the codespace. Run the code to create the app, until it is bug free. 

Step 8: Once the app is proven to be successful, switch over to the GitHub repository space. Within the newly created repository, add a file named requirements.txt that contains the list of libraries that need to be installed to run the app. Once typed, commit to the file space.


## Test Results
**Part _ Code**
``` cpp

```




## Discussion

This lab provided practical insight 



## Conclusion
This lab successfully demonstrated 

