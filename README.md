# GEOG_4910_Classification
I don't have any of my own coding to share.  
Here is an assignment I completed last semester. 


---
title: "Assigment-09"
author: "Lea Laslow"
date: "`r Sys.Date()`"
output: html_document
---

#### Exercise Background:

- Downloading data in an automated/efficient way and saving the data in an organized directory scheme is critical for data analysis.

This assignment will test your capacity to do that using loops!



__Check the end of the loops and downloading module for more visual hints__

- For this exercise, we will use the same __stations.csv__ data set used in class 


9.1 - Create a folder called stations and then:
```{r}

#I made the file. 
```

9.2 - Use one nested loop to:
- Create, inside the stations' folder, one folder for each of the following city_location – OGDEN, PARK, BEAVER, and CEDAR - __in UTAH!__
- Download, inside those folders, all station data for each of those locations. Stations for each location are contained in the Stations.csv file used in class.
__Hints:__
- Nested loops start with the most general loop and then get more specific
- Using absolute paths is a lot easier than using relative paths when working with nested loops 

__Files and loop structure - More hints__

First:
- You need a file (object/vector) with the names of the locations so you can loop through them. You will also use those names to find the code (ID) to download the station in each of those locations.

__Outer loop:__
Create folders and organize the data that you will need to guide the inner loop
__Inner loop:__
Use the guide that you organize on the outer loop to download the station data for each folder/location. 


```{r}
cities <-c("OGDEN", "PARK", "BEAVER", "CEDAR") #object containing cities
stations <-read.csv("C:/Users/faeri/Documents/exercise_data/stations_updated.csv") #import data
stations_UT <- stations[stations$state == "UT",] #object made of stations in utah
stations_UT <- stations_UT[-1,] #getting rid of first row, it had no data



for (c in 1:length(cities)) { #1st loop: creates destinations for downloaded data
  
  city = cities[c] 
  
  path <- paste0("C:/Users/faeri/Documents/stations/",city,"/") #made path for folders
  dir.create(path)
  station_list <- stations_UT[stations_UT$city == city,] #select the station for each city

  
  for (y in 1:length(station_list$ID)) { #length of list must be of column ($ID)
    Y<-station_list[y,1]
      HTTP <- paste0("https://www.ncei.noaa.gov/pub/data/ghcn/daily/by_station/",Y,".csv.gz")
      out_file_name <- paste0(path ,Y,".csv.gz") #path for file
  
      download.file(HTTP, out_file_name, mode = "wb")
   #downloads data and puts it in designated categories
  } 
}    
    
        
    
for (c in 1:length(cities)) { #3rd loop: shows data in folders(use skeleton of 1st loop)
  
  city = cities[c] 
  
  path <- paste0("C:/Users/faeri/Documents/stations/",city,"/") #made object, path for folders
  print(city) #had to use print in order to see them
  print(list.files(path)) #use print to show work
}   
    
    
    
      
  
 
















```



---

How long did it take you to complete this assignment?/
Answer in minutes: 210 minutes

---

Submit all code and output as a RMarkdown HTML document

---

Fim

Here is a graph I completed for another class

<img width="1389" height="464" alt="cause_of_death_bar" src="https://github.com/user-attachments/assets/5715b28f-a0ec-4341-adda-cc870110e055" />

