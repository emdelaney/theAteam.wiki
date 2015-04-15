**Product Name**: MAVERICK

**Team Members**: Daniel Ehmig, Matt Delaney, Matthew Young

### Tests

**Test Case Number**: A1-3-00.

**Author**: Daniel Ehmig et al.

**Name**: “Curse those right-wing extremists!”

**Purpose**: When successful, the test demonstrates that the filtering mechanism successfully filters a dataset when viewing a particular year.

**Preconditions**:

1. The computer is turned on and has an active connection to the Internet.
1. The computer has the latest version of the Google Chrome browser installed. The test **should fail** on Chrome versions below 38. Verify that you are using the latest version of Chrome (> 38) before proceeding.
1. The publicly accessible GitHub site is not down.

**Steps**: 

1. Navigate to the following GitHub repository: https://github.com/emdelaney/theAteam.
1. Switch to the “Master” branch if it is not already shown.
1. Download the entire branch as a .zip file, using the “Download ZIP” button on the right sidebar of the page.
1. Extract and open the downloaded .zip file.
1. In the root of the extracted folder, locate the file “index.html.”
1. Open “index.html” with the Google Chrome browser.
1. Once the page had loaded, the front-end for the MAVERICK tool should be displayed.
1. From the drop-down menu labeled ‘Dataset’, select the “Homosexual Sex Relations” dataset from the menu.
1. Ensure that the year 1973 is selected from the drop-down menu labeled “Year”.
1. Directly to the left of the central bar graph, there are two groups of filtering selectors labeled ‘Gender’ and ‘Political Association.’ Click on the selector labeled ‘Male’ in the ‘Gender’ group, then click on the selector labeled ‘Strong Republican’ in the ‘Political Association’ group. 




**Postcondition**: After both of the selectors are highlighted, the height of the bar labeled ‘Always Wrong’ increases by a noticeable amount. “Noticeable” is defined here as being able to observe the bar moving, regardless of the actual amount it moves. The heights of the bars labeled ‘Not Wrong at All’ and ‘Sometimes Wrong’ should decrease by a noticeable amount. If necessary, one can deselect the filter selectors and retry the test as many times as needed.

----

Note: This page is based on this test document: https://github.com/crenshaw/thelibrarians/wiki/Test-Session-Suite-0

**Test Case Number**: A1-3-01.

**Author**: Daniel Ehmig et al.

**Name**: “Ugh, the annoying independent has something say too”

**Purpose**: When successful, the test case demonstrates that the filtering combination for the currently selected dataset can be updated while a visualization over time is occurring.

**Preconditions**: 

1. The computer is turned on, and the latest version of the Google Chrome browser is installed. The test **should fail** on Chrome versions below 38. 
1. The files from Test Case A1-3-00 are already downloaded to the computer. 
2. The MAVERICK tool is already loaded on the Google Chrome browser in the postcondition state from Test Case A1-3-00.

**Steps**: 

1. Ensure that the “Homosexual Sex Relations” dataset is selected with the year 1973 being shown in the ‘Year’ drop-down menu.
1. Deselect all filters that may currently be highlighted.
1. Select the ‘Strong Republican’ filter from the ‘Political Association’ filtering group.
1. Press the Play icon located directly above the central bar graph.
1. __Before__ the animation reaches the year 2000, select the ‘Independent’ filter from the ‘Political Association’ filtering group. 
1. Press the Play icon again to continue the animation.


**Postcondition**: The animation continues from whatever year was shown when the ‘Independent’ filter was selected. The continued animation uses the new filtering combination of ‘Strong Republican’ and ‘Independent.’

----
