Download "take_photo.py" from the following Github Repository:
https://github.com/markwsilliman/turtlebot/

Place the "take_photo.py" file in your source code folder with your main python file to run all the scripts. 

Open "take_photo.py" and edit line 71 to name your image. Change the word 'photo' in 'photo.jpg' to the desired name. If you want to save PNGs, change the file type from '.jpg' too '.png'.
 
Line 71:
`img_title = rospy.get_param('~image_title', 'photo.jpg')`




