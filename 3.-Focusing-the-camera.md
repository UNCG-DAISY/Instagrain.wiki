# Focusing the Camera: 

## For the first time:

Focusing the camera can be challenging for the first time, since you are balancing the aperture and focus. 

(You may want to disconnect the screen and plug the raspi into a larger screen via hdmi. This makes it easier to evaluate the focus. )

(If you have a printed [focusing jig](./focuscover.stl), remove the [camera tent/hood](./Camcover.stl) and attach the jug. This allows for better access to the camera for adjusting focus and aperture.)

1. Boot up the raspi and run the [`preview.py`](./preview.py) script.

2. Focus the camera by twisting the HD lens itself (this step might take a while).

3. You can also adjust the aperture, which is the finger screw that is closest to the end of the lens. You will need to unscrew it, and then modify the aperture. You can look into teh camera to visually inspect the aperture leaves. It is recommended to keep a small aperture for a large depth of field and wide range of focused objects. 

3. Once the camera is in focus, tighten down all the camera screws.
(if you removed the camera 'tent' and used the focusing jig, replace the tent on the case by inserting the pegs and twisting)

(if you used a large screen, make sure the touch screen is hooked back up and the camera is working

## Other tips and notes:

The Ring Light intensity can be adjusted through code, so if you need to increase or decrease the lighting, feel free to modify `ringledon.py`. 