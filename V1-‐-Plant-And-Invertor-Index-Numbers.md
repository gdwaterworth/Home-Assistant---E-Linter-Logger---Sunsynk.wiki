At the moment there is a hard limit to get the 1st 10 Inverters/plants.
If need be I can up the cap fairly easily. 

There is a sensor to control which invertor list method to use

Method 0 Should be fine for most people. 

Method 1 Can be used for people with invertors in different plants. This may not work depending on permissions granted in the App

![image](https://github.com/gdwaterworth/Home-Assistant---E-Linter-Logger---Sunsynk/assets/87119523/0b5449f3-3090-47c3-914f-7b43815e4948)

There are 3 sensors used to control the index value

The plant index is to select the correct plant 

The Invertor 1 & 2 index is to select the correct invertors 


![image](https://github.com/gdwaterworth/Home-Assistant---E-Linter-Logger---Sunsynk/assets/87119523/df1de2fd-858b-4bbd-940e-88087d699efe)

To get the correct indexes look at the following sensors with development tools when everything is running.
Look at the number circled in green. That is the index value. Find the correct one in the list.
In the sensor templates above just edit in the index numbers you want.

![image](https://github.com/gdwaterworth/Home-Assistant---E-Linter-Logger---Sunsynk/assets/87119523/0c8a14e0-3607-4bd6-bdc1-11a274db2e7a)

And the invertor list 

![image](https://github.com/gdwaterworth/Home-Assistant---E-Linter-Logger---Sunsynk/assets/87119523/e1fcc153-f99b-478e-91a5-ebc0383fb81d)

