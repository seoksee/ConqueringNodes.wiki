## Project Progress Report 
**Last modified date:** 20/5/2020 <br>
The Progress: <br>
1. Create nodes with user input n<br>
2. Display the nodes on a graph<br>
3. Helped in drawing the flowchart for program design.<br>

The problem encountered and solution: <br>
1. **Problem:** wanted to use *drawOval* method to plot the nodes but it only allows us to plot on int xy-plane<br>
   **Solution:** use *Ellipse2D.Float* to plot the circle and *Graphics2D.fill(circle)* to fill the circle with black color.
2. **Problem:** for coordinates of (\*,0) to (\*,30) will not be shown on the JFrame because the region is taken by title bar.<br>
   **Solution:** set the coordinates of y to be from 30-1030 to keep the plane to be 1000x1000.
3. <br>