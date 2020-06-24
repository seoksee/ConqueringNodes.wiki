## Project Progress Report 
**Last modified date:** 12/6/2020 <br>
The Progress: <br>
1. Create nodes with user input n<br>
2. Display the nodes on a graph<br>
3. Helped in drawing the flowchart for program design.<br>
4. Add edges by choosing 2 nodes randomly which are not attached to any lines.<br>
5. Display the edges on JFrame.
6. Create multi-threads to form the edges.
7. Display edges with different colors, according to the threads.
8. Count attempts of each thread and exit the program when attempt>20.

The problem encountered and solution: <br>
1. **Problem:** wanted to use *drawOval* method to plot the nodes but it only allows us to plot on int xy-plane<br>
   **Solution:** use *Ellipse2D.Float* to plot the circle and *Graphics2D.fill(circle)* to fill the circle with black color.
2. **Problem:** for coordinates of (\*,0) to (\*,30) will not be shown on the JFrame because the region is taken by title bar.<br>
   **Solution:** set the coordinates of y to be from 30-1030 to keep the plane to be 1000x1000.
3. **Problem:** wanted to use *drawLine* method to draw the edges connecting 2 nodes but it only allows us to plot on int xy-plane<br>
   **Solution:** use *Line2D.Float* to set the first and second coordinates of the line and *Graphics2D.draw(Shape line)* to draw the line on JFrame.
4. **Problem:** the edge drawn is not coming out exactly form the center of the circle, it looks a bit off scale. Then, it was found out that the coordinates used to draw the circle is not the center of the circle.<br>
**Solution:** when plotting the circle, it should be (x-radius, y-radius, diameter, diameter) to make sure that the coordinates given are at the center of the circle, rather than just (x, y, diameter, diameter), this will make the coordinates to be at the top-left corner of the circle.
5. **Problem:** when setting rendering hints antialiasing on to remove the jaggy effect of the lines, it will make the background transparent.<br>
**Solution:** call super.paint(Graphics2D); after setting all the rendering hints will solve the problem.