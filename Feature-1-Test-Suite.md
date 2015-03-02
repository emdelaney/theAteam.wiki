**Product Name**: MAVERICK

**Team Members**: Daniel Ehmig, Matt Delaney, Matthew Young

### Tests

**Test Case Number**: A-1-00.

**Author**: Daniel Ehmig.

**Name**: "A Single Year, A Single Dataset"

**Purpose**: When successful, this test demonstrates a bar graph visualization of the "Wife Should Help Husbands Career First" Dataset for the year 1977.

**Precondition**: The computer is turned on and has an active connection to the Internet. The computer has the latest version of the Google Chrome browser installed. The test **should fail** on Chrome versions below 38. Verify that you are using the latest version of Chrome (> 38) before proceeding. The publicly accessible GitHub site is not down.

**Steps**: 

1. Navigate to the following GitHub repository: https://github.com/emdelaney/theAteam.
1. Switch to the branch named “Feature1.”
1. Download the entire branch as a .zip file, using the “Download ZIP” button on the right sidebar of the page.
1. Extract and open the downloaded .zip file.
1. In the root of the extracted folder, locate the file “index.html.”
1. Open “index.html” with the Google Chrome browser.
1. Once the page had loaded, the front-end for the MAVERICK tool should be displayed.


**Postcondition**: A single, correctly labeled bar graph is visible in the center of the page. In the graph, four bars are visible in the following order: “Strongly Disagree,” “Disagree,” “Agree,” and “Strongly Agree.” Their values will be approximately 6.7, 36.3, 43.2, and 13.8, respectively. In the Dataset drop-down menu to the left and above the graph, the text “Wife Should Help Husbands Career First” will be visible. The graph will also be titled as such. In the Year drop-down menu above the graph on the right, the value 1977 is displayed.

----

Note: This page is based on this test document: https://github.com/crenshaw/thelibrarians/wiki/Test-Session-Suite-0

**Test Case Number**: A-1-01.

**Author**: Daniel Ehmig.

**Name**: "Visualizing Different Years"

**Purpose**: When successful, this test demonstrates a bar graph visualization of the Dataset "Wife Should Help Husbands Career First" for years other than 1977 where data is available.

**Precondition**: The computer is turned on, and the latest version of the Google Chrome browser is installed. The test **should fail** on Chrome versions below 38. The files from Test Case A-1-00 are already downloaded to the computer. The MAVERICK tool is already loaded on the Google Chrome browser in the postcondition state from Test Case A-1-00.

**Steps**: 

1. With the MAVERICK page in the exact postcondition state from Test Case A-1-00, select a value from the Year drop-down menu above the graph and to the right.
1. The value should be distinct from 1977.


**Postcondition**: With a value distinct from 1977 selected, the graph will display the following values for the bars for each particular year value:


|Year |Strongly Disagree |Disagree |Agree |Strongly Agree|
|:---:|:----------------:|:-------:|:----:|:------------:|
|1985 |6.6               |30.3     |47    |16.1          |
|1986 |6.2               |29.6     |47.5  |16.8          |
|1988 |4.5               |26.6     |48.6  |20.3          |
|1989 |5.2               |22.8     |51.1  |20.9          |
|1990 |3.5               |25       |51.4  |20.1          |
|1991 |3.1               |26.2     |51.1  |19.6          |
|1993 |3.4               |19.8     |56.2  |20.6          |
|1994 |3.1               |17.9     |56.9  |22.1          |
|1996 |3                 |17.2     |55.4  |24.4          |
|1998 |2.6               |16.2     |56.2  |25.1          |

----
