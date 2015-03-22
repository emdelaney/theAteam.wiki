**Product Name**: MAVERICK

**Team Members**: Daniel Ehmig, Matt Delaney, Matthew Young

### Tests

**Test Case Number**: A1-2-00.

**Author**: Daniel Ehmig.

**Name**: “A tour through time, all at 88 miles per hour”

**Purpose**: When successful, this test demonstrates that the visualization over time animation is functioning correctly for the dataset "Wife Should Help Husbands Career First".

**Precondition**: The computer is turned on and has an active connection to the Internet. The computer has the latest version of the Google Chrome browser installed. The test **should fail** on Chrome versions below 38. Verify that you are using the latest version of Chrome (> 38) before proceeding. The publicly accessible GitHub site is not down.

**Steps**: 

1. Navigate to the following GitHub repository: https://github.com/emdelaney/theAteam.
1. Switch to the “Master” branch if it is not already shown.
1. Download the entire branch as a .zip file, using the “Download ZIP” button on the right sidebar of the page.
1. Extract and open the downloaded .zip file.
1. In the root of the extracted folder, locate the file “index.html.”
1. Open “index.html” with the Google Chrome browser.
1. Once the page had loaded, the front-end for the MAVERICK tool should be displayed.
1. Ensure that the dataset “Wife Should Help Husbands Career First” is selected from the drop-down menu labeled “Dataset”.
1. Ensure that the year 1977 is selected from the drop-down menu labeled “Year”.
1. Click on the play icon situated in the center directly above the bar graph.



**Postcondition**: The bar graph animates through each year until the year 1998. The graph animates through the years 1977, 1985, 1986, 1988, 1989, 1990, 1991, 1993, 1994, 1996, and 1998 in that order, updating the graph with each passing year. The animation stops at the year 1998.  If insufficient attention was paid to the animation to correctly notice each year, the play button can be clicked again to restart the animation.

----

Note: This page is based on this test document: https://github.com/crenshaw/thelibrarians/wiki/Test-Session-Suite-0

**Test Case Number**: A1-2-01.

**Author**: Daniel Ehmig.

**Name**: “Hit the Brakes!”

**Purpose**: When successful, this test demonstrates that the visualization over time animation can be stopped at any year with the play/pause button.

**Precondition**: The computer is turned on, and the latest version of the Google Chrome browser is installed. The test **should fail** on Chrome versions below 38. The files from Test Case A1-2-00 are already downloaded to the computer. The MAVERICK tool is already loaded on the Google Chrome browser in the postcondition state from Test Case A1-2-00.

**Steps**: 

1. With the MAVERICK page in the exact postcondition state from Test Case A1-2-00, click the play icon again.
1. Before the animation reaches the final year, click the button, which has now changed to display the pause icon, again.



**Postcondition**: The animation stops at whatever year was being displayed when the pause icon was clicked.

----

**Test Case Number**: A1-2-02.

**Author**: Daniel Ehmig.

**Name**: “Give me some new data for once!”

**Purpose**: When successful, this test demonstrates that a dataset distinct from "Wife Should Help Husbands Career First" can be displayed on the bar graph.

**Precondition**: The computer is turned on, and the latest version of the Google Chrome browser is installed. The test **should fail** on Chrome versions below 38. The files from Test Case A1-2-00 are already downloaded to the computer. The MAVERICK tool is already loaded on the Google Chrome browser in the postcondition state from Test Case A1-2-01.

**Steps**: 

1. With the MAVERICK page in the exact postcondition state from Test Case A1-2-01 or Test Case A1-2-00, select the dataset “Homosexual Sex Relations” from the drop-down menu labeled “Dataset”.




**Postcondition**: The graph now displays response data for the dataset “Homosexual Sex Relations” for the year 1973. The following data should be displayed in the graph, to one’s best approximation for each bar’s position:


|Not Wrong at All |Sometimes Wrong |Almost Always Wrong |Always Wrong |
|:---------------:|:--------------:|:------------------:|:-----------:|
|11.2             |7.7             |6.7                 |72.5         |



----
