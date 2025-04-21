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

**Prompt 1**

Goal: I wanted to make the python function to filter and map the data of the database I uploaded.

Model: Chat Gpt 4o

Complete prompt: "i am using anaconda cloud and have uploaded a csv file with my data into the cloud space, now i need to generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition.  and then create a map that pinpoints the location of every station in the database."

**Prompt 2**

Goal: I needed the ai to focus on the mapmaking portion

Model: Chat Gpt 4o

Complete prompt: " ok, that listed the names and location, but now i need to make an interactive map "

**Prompt 3**

Goal: I wanted the ai to filter and plot the data from a different database based on the criteria given.

Model: Chat Gpt 4o

Complete prompt: "Now i need to generate a Python function that accesses the database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time."

**Prompt 4**

Goal: The ai was tryiong to do too much, so I asked it to focus on the single characteristic.

Model: Chat Gpt 4o

Complete prompt: "i only need to specify the characteristic name, then i need to to plot the characteristic for the whole year for sites that have it present "

**Prompt 5**

Goal: I needed it to plot chronologically.

Model: Chat Gpt 4o

Complete prompt: "the trend needs to be plotted chronologically"

**Prompt 6**

Goal: I needed the code to be able to modify two characteristics.

Model: Chat Gpt 4o

Complete prompt: "can you modify the code such that you can ask for two characteristics at the same time. "

**Prompt 7**

Goal: I needed the ai to develop a streamlit app capable of presenting the previously generated functions.

Model: Chat Gpt 4o

Complete prompt: "In this section your goal is to develop a Streamlit app that allows the user to upload both databases used in Part 1 and 2, to search for a contaminant in the databases. Once a contaminant has been selected you should be able to define the range of values and dates that you want to show. After modifying the ranges, update the map showing the location of the stations with the contaminant within that range and measured during the time frame. It should also show you a trend over time of the contaminant in all the stations shown. "

**Prompt 8**

Goal: I needed the slider values to change based on the contaminant.

Model: Chat Gpt 4o

Complete prompt: "can you adjust the slider to fit the min and max values for the selected contaminant."

URL: https://usgsapp.streamlit.app

``` cpp
import streamlit as st
import pandas as pd
import folium
from streamlit_folium import st_folium
import matplotlib.pyplot as plt

st.title("Water Quality Data Explorer")
st.write("Upload location and water quality databases to explore contaminant data.")

# Upload CSV files
location_file = st.file_uploader("Upload Location Database (e.g., stations.csv)", type=["csv"])
wq_file = st.file_uploader("Upload Water Quality Database (e.g., results.csv)", type=["csv"])

# Column definitions
LOCATION_ID_COL_LOC = "MonitoringLocationIdentifier"
LATITUDE_COL = "Latitude"
LONGITUDE_COL = "Longitude"
LOCATION_ID_COL_WQ = "MonitoringLocationIdentifier"
CONTAMINANT_COL = "CharacteristicName"
VALUE_COL = "ResultMeasureValue"
DATE_COL = "ActivityStartDate"

# Load data if files are uploaded
if location_file and wq_file:
    try:
        location_df = pd.read_csv(location_file)
        st.success("Location database uploaded successfully!")
    except Exception as e:
        st.error(f"Error loading location database: {e}")
        location_df = None

    try:
        wq_df = pd.read_csv(wq_file)
        st.success("Water quality database uploaded successfully!")
    except Exception as e:
        st.error(f"Error loading water quality database: {e}")
        wq_df = None

    if location_df is not None and wq_df is not None:
        # User selects a contaminant to explore
        unique_contaminants = wq_df[CONTAMINANT_COL].unique()
        selected_contaminant = st.selectbox("Select Contaminant", unique_contaminants)

        # Filter water quality data for selected contaminant
        contaminant_df = wq_df[wq_df[CONTAMINANT_COL] == selected_contaminant].copy()
        contaminant_df[VALUE_COL] = pd.to_numeric(contaminant_df[VALUE_COL], errors='coerce')
        contaminant_df[DATE_COL] = pd.to_datetime(contaminant_df[DATE_COL], errors='coerce')
        contaminant_df.dropna(subset=[VALUE_COL, DATE_COL], inplace=True)

        # Slider to filter value range
        min_val, max_val = contaminant_df[VALUE_COL].min(), contaminant_df[VALUE_COL].max()
        selected_range = st.slider(
            f"Select Value Range for {selected_contaminant}",
            min_value=float(min_val),
            max_value=float(max_val),
            value=(float(min_val), float(max_val))
        )

        # Date range selector
        min_date = contaminant_df[DATE_COL].min()
        max_date = contaminant_df[DATE_COL].max()
        start_date = st.date_input("Start Date", min_date)
        end_date = st.date_input("End Date", max_date)

        # Apply filters
        filtered_wq_df = contaminant_df[
            (contaminant_df[VALUE_COL] >= selected_range[0]) &
            (contaminant_df[VALUE_COL] <= selected_range[1]) &
            (contaminant_df[DATE_COL] >= pd.to_datetime(start_date)) &
            (contaminant_df[DATE_COL] <= pd.to_datetime(end_date))
        ].copy()

        # Merge with location data for map plotting
        merged_df = pd.merge(
            location_df,
            filtered_wq_df,
            left_on=LOCATION_ID_COL_LOC,
            right_on=LOCATION_ID_COL_WQ,
            how="inner"
        )

        if not merged_df.empty:
            st.subheader("Monitoring Stations with Selected Contaminant")
            mid_lat = merged_df[LATITUDE_COL].mean()
            mid_lon = merged_df[LONGITUDE_COL].mean()
            m = folium.Map(location=[mid_lat, mid_lon], zoom_start=10)

            for _, row in merged_df.iterrows():
                folium.Marker([row[LATITUDE_COL], row[LONGITUDE_COL]],
                              popup=row[LOCATION_ID_COL_WQ]).add_to(m)

            st_folium(m, width=700, height=500)

        # Plot contaminant trends over time
        if not filtered_wq_df.empty:
            st.subheader(f"Trend of {selected_contaminant} Over Time")
            fig, ax = plt.subplots(figsize=(10, 6))

            for site in filtered_wq_df[LOCATION_ID_COL_WQ].unique():
                site_data = filtered_wq_df[filtered_wq_df[LOCATION_ID_COL_WQ] == site].sort_values(by=DATE_COL)
                ax.plot(site_data[DATE_COL], site_data[VALUE_COL], label=site)

            ax.set_xlabel("Time")
            ax.set_ylabel(selected_contaminant)
            ax.legend(title="Station")
            ax.grid(True)
            plt.xticks(rotation=45)
            plt.tight_layout()
            st.pyplot(fig)
        else:
            st.info("No data found for the selected contaminant within the specified range.")
```

This Streamlit application is designed to help users explore water quality data interactively using uploaded CSV files. It begins by prompting the user to upload two datasets: one containing information about monitoring station locations (including latitude, longitude, and a station identifier), and another with water quality measurements (including dates, contaminant names, and concentration values). Once both files are uploaded, the app loads and processes the data, converting key columns to numeric and datetime formats and removing invalid or missing entries to ensure clean, usable datasets.
After the data is processed, users can select a specific contaminant of interest from a dropdown list. The app then filters the dataset to include only measurements for that contaminant. Users can further refine their exploration using a value range slider to select the concentration levels they want to view and date pickers to narrow the timeframe. The app then filters the dataset accordingly. If valid data is available after filtering, the app merges it with the station location data to enable geographic visualization. It uses the Folium library to display an interactive map with markers showing the locations of monitoring stations that detected the selected contaminant within the specified range. In addition to the map, the app generates a line plot showing how the contaminant levels change over time at each station. This time series plot helps users identify spatial and temporal trends in the water quality data. Overall, the app offers an intuitive, visual way to analyze environmental datasets and is particularly valuable for students, scientists, and public agencies monitoring pollution or water safety.



## Discussion

This lab demonstrated how Python and AI tools can simplify the process of working with large, messy environmental datasets. Using pandas, we efficiently filtered and visualized water quality data from USGS. The LLM AI was helpful in generating code quickly and accurately, especially for tasks like plotting and building a Streamlit app. Creating the app provided valuable experience in deploying interactive data tools. Users can now explore contaminants by location, date, and value range in a visual, user-friendly way. Overall, the lab showed how combining programming, AI, and web tools can make complex data more accessible and meaningful.



## Conclusion
This lab effectively combined data science, environmental engineering, and AI to tackle the real-world challenge of analyzing water quality data. By using Python’s pandas for data cleaning and visualization, and Streamlit for app development, we gained valuable experience in both backend processing and frontend deployment. The integration of LLM AI for code assistance showed how AI can act as a productive partner in programming and analysis tasks. Overall, the lab not only reinforced core programming concepts but also introduced modern tools that can support future work in environmental monitoring and engineering.



