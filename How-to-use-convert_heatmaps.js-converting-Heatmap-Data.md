[`convert_heatmaps.js`](https://github.com/camicroscope/Distro/blob/develop/migrate/convert_heatmaps.js) is a Node.js tool, which is designed to convert Quip2.0's heatmap to Quip3.0's heatmap.

### How to use it?

**prerequisite:** Node.js -- [How to install Node.js](https://nodejs.org/en/download/)<br>
**step 1:** Download [`convert_heatmaps.js`](https://github.com/camicroscope/Distro/blob/develop/migrate/convert_heatmaps.js).<br>
**step 2:** Create a new folder with two subfolders(input and output).<br>
**step 3:** Put Quip2.0's heatmap JSON files into `./input` folder.<br>
**step 4:** Open command-line/terminal. go to the new folder that you created. run `node convert_heatmaps.js`.

### File Structure:
**.**<br>
**├&nbsp;input** # Quip2.0's heatmap JSON files<br>
**├&nbsp;output** # convert result - quip3.0's heatmap JSON files<br>
**└&nbsp;covert_heatmap.js** # converter program

### CAUTION
For converting the numerous heatmap JSON files, increasing the memory limit use command `--max-old-space-size= 4096` (increase to 4GB). It can be avoid the memory limit issue - `FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory`.