# Camera Usage:

## The GUI:

When the Raspi is booted up, double click on the RUN.sh script. 
Once the GUI is booted up you will see a (random) 5 letters appear on the upper right of the screen - this is the name of the session and also the name of the folder on the RasPi where the images are stored. We recommend writing down this 5 letter code in your field notebook, as well as a description of the session (in case the GPS malfunctions).

The GUI has two buttons on the upper left: **preview** and **Capture**  

**Preview** will show a live few-second preview of the camera, make sure there is no large shells, sticks, or debris. This is also helpful to make sure that the lens cap is off (!!), check for focus and appropriate lighting.

**Capture** will actually take an image and run through the grain size code. It should take a few seconds. You will see:
- An image of sediment will appear in the middle of the GUI. 
- GPS info (Lat/Long/elevation) will appear in the lower left
- Grain size info will appear on the right side of the GUI (you can click the plot to toggle between the pdf & cdf).

All Photos and a text file will be stored in the session folder (recall those 5 random letters). The text file will have every photo with the time taken, corresponding GPS coordinates, altitude, and grain size percentiles  

NOTE: -9999 under lat, lon, and alt means the GPS can not get a lock on coordinates. For best GPS results use external GPS.  

The photos are full size (2048px x 2048px) as well as a folder of center-crops ( 1024px x 1024px). These crops are used in the model, an minimize the edge distortion from the wide angle lens. 

photos  
<img width="718" alt="Screen Shot 2021-07-21 at 11 56 56 AM" src="https://user-images.githubusercontent.com/72474059/126538800-ce039c6b-e40f-4c60-90d1-a071767147ba.png"> 
cropped photos  
<img width="717" alt="Screen Shot 2021-07-21 at 2 11 52 PM" src="https://user-images.githubusercontent.com/72474059/126538848-ac084483-d7b8-41e1-9a25-d67f0b4ee5e7.png">  
Example text file  
<img width="1370" alt="Screen Shot 2021-07-21 at 2 16 31 PM" src="https://user-images.githubusercontent.com/72474059/126542683-53ad00b9-8314-4e10-8d9b-7ab32bca3c4f.png">
