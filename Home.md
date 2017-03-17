# Augmented Reality with Physics based Interaction using Edge Detection 
__Augmented Reality through Interactive Graphics__

Augmented reality through the use of interactive web graphics.
A JavaScript application that will take a stream of images and process them to allow graphics to interact with the images. Through edge detection, computer generated shapes among other objects will be able to interact with images of the real-world.

Goal:  
Be able to take a video stream of a whiteboard from a webcam, and with the image frames from the video stream detect the edges of lines being drawn. A computer generated shape among other potential objects would be able to interact with the edges. The objects are then superimposed on the original frames, and the altered frames are shown back to the user in real-time on there computer screen.

Approach:
  
Initial Modules  

1. Initially create the algorithms necessary to load an image onto a JavaScript canvas element.  
1. From there apply a grayscale filter to be then passed to the edge detector.  
1. The Sobel edge detector will be used to calculated the x and y components of the edges for each pixel in the image.  
1. A simple physics engine will be implemented that will test collisions of computer generated objects with the edges.   The physics engine will also determine what change of direction an object will take when a collision occurs.  
1. A rendering engine will then take the data from the physics engine and superimpose the computer generated object(s) onto a canvas element.  
1. After these modules are complete, any input image should then have an object such as a ball bouncing and interacting with the edges in the image. 
 
Real-Time Components  

1. WebRTC will be used to obtain image frames of the live webcam video stream.  
1. The previous components will be optimized to run faster i.e. only apply the filter/detector around the object(s) to since the area around the object is the only important part of each image frame when there is a video stream.  
1. After the real-time component is created, the user of the application should be able to draw lines on a whiteboard and see an object interact with the lines they drew, thus showing them an augmented reality. 