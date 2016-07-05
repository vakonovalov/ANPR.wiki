### Welcome to the ANPR wiki!

#### ANPR - Automatic Number Plate Recognition 
(see wiki https://en.wikipedia.org/wiki/Automatic_number_plate_recognition).


#### Main steps

1. Localization number plate.
2. Normalization of received image.
3. License Plate Recognition characters.

#### Involved algorithms

For detecting license number plate auto we use trained Haar-cascade (Viola–Jones object detection framework)

https://en.wikipedia.org/wiki/Haar-like_features - Haar-like features

https://en.wikipedia.org/wiki/Viola%E2%80%93Jones_object_detection_framework - Viola–Jones object detection framework



#### Links to additional resources

https://yadi.sk/d/2ouH57BHt2NM3 - Russian plates samples. Folders inside archive:

1. FullPlate - raw images of cars with plates.
2. CropNumbers - cropped car plates. 
3. symbols - croppes symbols from plates.

https://yadi.sk/d/ec8BlO5lt2TAH - [OpenCV](http://opencv.org/)(v2.4.13 and v3.1.0) and [Emgu CV](http://www.emgu.com/wiki/index.php/Main_Page) (v2.4.10.1940 and v3.1.0.2282) assembly for project 