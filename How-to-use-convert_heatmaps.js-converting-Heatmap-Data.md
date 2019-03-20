`convert_heatmaps.js` is a Node.js tool, which is designed to convert Quip2.0's heatmap to Quip3.0's heatmap.

### How to use it?

**prerequisite:** Node.js -- [How to install Node.js](https://nodejs.org/en/download/)

**step 1:** create a new folder with two subfolders(input and output).<br>
**step 2:** put Quip2.0's heatmap JSON files into `./input` folder.<br>
**step 3:** open command-line/terminal. go to the new folder that you created. run `node convert_heatmaps.js`.

### File Structure:
*.*<br>
*├&nbsp;input* <span color='blue'>Quip2.0's heatmap JSON files</span><br>
*├&nbsp;output* <span color='blue'>convert result - quip3.0's heatmap JSON files</span><br>
*└&nbsp;covert_heatmap.js* <span color='blue'>converter program</span>