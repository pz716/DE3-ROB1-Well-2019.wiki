## Image Recognition - Position and Angle of the Spawned Brick
After the image has been saved, it is read by the OpenCV using the 'imread' function before the object is passed to the 'brick_boi' (building orientation index) function. From here the image is cropped to remove the grippers from view, before being processed into BGR colour-space, then desaturated and blurred.   
`img = image[:, 216:481] #crop image to remove grippers from view`  
![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/colour%20brick.png)  
`img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB) #convert colourspace to RGB`  
![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/bgr.png)  
`gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY) #desaturate image`  
![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/Blackwhite.png)  
`blur = cv2.medianBlur(gray, 5) #blur image`  
![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/Blurred.png)  
The 'adaptive threshold' algorithm returns the edges detected inside the image.  
  
`adapt_type = cv2.ADAPTIVE_THRESH_GAUSSIAN_C #threshold value is the weighted sum of neighborhood values where weights are a Gaussian window.`  
        `thresh_type = cv2.THRESH_BINARY_INV #define threshold type, hard border between pixels`  
        `bin_img = cv2.adaptiveThreshold(blur, 255, adapt_type, thresh_type, 11, 2) #11 is the size of the pixel  neighbourhood used to find the threshold value. 2 is the constant subtracted from the mean`   
![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/Figure_1.png)  
From here the 'houghlines' algorithm returns the lines of best fit between all the edge points. The lines are described in Hesse normal form to avoid infinite or zero gradients. The 'cv2.kmeans' algorithm is used to segment the lines into horizontal and vertical, as these are the intersections we are interested in. This is done by  multiplying the angle by 2 and comparing it to a unit circle.  
`labels, centers = cv2.kmeans(pts, k, None, criteria, attempts, flags)[1:]`  
Two further functions, 'intersections' and 'segmented_intersections' use linear algebra to solve the coordinates of each intersection between the segmented lines and arrange them in order. The coordinates of each intersection are plotted using 'matplotlib'.  
` A = np.array([`  
        `[np.cos(theta1), np.sin(theta1)],`  
        `[np.cos(theta2), np.sin(theta2)]`  
    `])`  
    `b = np.array([[rho1], [rho2]])`  
    `x0, y0 = np.linalg.solve(A, b)`  
![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/corners.png)  
The 'kmeans cluster' function is used to return 4 clusters of the intersections, which accurately correspond to the corners of the brick. One corner is discarded at random as this it is no longer required and the remaining 3 are plotted.  
`kmeans = KMeans(n_clusters=4, random_state=0).fit(newintersections) #find and return 4 averaged clusters of coordinates`  
![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/3%20corners.png)  
Lines are calculated from the remaining 3 points' coordinates in order to form a right angled triangle. The length of each line is found using Pythagoras.  
`line1 = [centers[0,0]-centers[1,0], centers[0,1]-centers[1,1]]`  
`line1len = math.sqrt((line1[0]**2)+(line1[1]**2))`  

The 2nd longest line is found by removing the max and min values from a list of line lengths, this line is chosen as it is of known length and enables us to create a scaling factor that converts pixels to meters. This will allow the algorithm to work regardless of the apparent size of the brick in the cameras frame, and could also be used to calculate the vertical distance between the camera and the gripper, but this was not necessary as the table was of known height. Arctan2 is used to calculate the angle of the line, giving us the angular offset that the gripper must rotate through to align itself with the brick.  
`angle = np.arctan2(shortestline[0], shortestline[1])`  
The center of the brick was found by taking the average of the 4 coordinates of the corners.  
`averagecenters[0] = (centers4[0,0] + centers4[1,0]+ centers4[2,0]+ centers4[3,0])/4 #find center of brick (x coordinate)`  
        `averagecenters[1] = (centers4[0,1] + centers4[1,1]+ centers4[2,1]+ centers4[3,1])/4 #find center of brick (y coordinate)`  

The x and y error could then be found by subtracting the center of the image from the center of the brick, and multiplying it by the scaling factor.  
`yerror = y_offset -(scalefactor * (averagecenters[0]- img.shape[1]/2)) #calculate x offset`  
        `xerror = x_offset - scalefactor * (averagecenters[1]- img.shape[0]/2)  #calculate y offset`  

The 2 center points are plotted on top of the image and the plot is saved to the computer before being resized and displayed on the robot's screen.
`plt.savefig(<filepath>)`  
`im1=im1.resize((800,600),Image.BICUBIC) `  
`im1.save(<filepath>)`  
![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/plot8.png)  
Finally the x error, y error and angular offset are returned by the function. If the algorithm is unable to find any corners, the code has an exception to the returned error message and will return a string of zeros instead.