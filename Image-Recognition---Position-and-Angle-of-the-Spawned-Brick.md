# Image Recognition - Position and Angle of the Spawned Brick
After the image has been saved, it is read by the OpenCV using the 'imread' function before the object is passed to the 'brick_boi' (building orientation index) function. From here the image is processed into grayscale and blurred, before being cropped to remove the grippers from the image.   
`img = image[:, 216:481] #crop image to remove grippers from view`  
`img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB) #convert colourspace to RGB`  
`gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY) #desaturate image`  
`blur = cv2.medianBlur(gray, 5) #blur image`  
The 'adaptive threshold' algorithm returns the edges detected inside the image. From here the 'houghlines' algorithm returns the lines of best fit between all the edge points. The lines are described in Hesse normal form to avoid infinite or zero gradients.