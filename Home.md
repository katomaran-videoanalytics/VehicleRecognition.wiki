Welcome to the VehicleRecognition wiki!

# MY APPROACH:
### ENTRY CAM:

  1)The input for car detection will be taken from PrivateHire focused cam.

  2)After car detection two functions will be called one is private detect and another one is number plate detection.

  3)In number plate detection ,the text will be extracted by Google Vision API.

  4)After this, the text with highest accuracy will be chosen.

  5)After this, the data will pushed into database(We use postgresql)

### EXIT CAM:

  1)The car detection will be processed.

  2)After a certain distance the number plate detection will be triggered.

  3)In number plate detection ,the text will be extracted by Google Vision API.

  4)After this, the text with highest accuracy will be chosen.

  5)After this, the data will pushed into database(We use postgresql)

### DETECTION PART:
FOR CAR DETECTION :  I referred this [link](https://www.pyimagesearch.com/2017/09/11/object-detection-with-deep-learning-and-opencv/)

FOR NUMBER PLATE AND PRIVATEHIRE DETECTION :  I referred this [Youtube Playlist](https://www.youtube.com/watch?v=COlbP62-B-U&list=PLQVvvaa0QuDcNK5GeCQnxYnSSaar2tpku)

FOR TEXT EXTRATION :  I referred this [VISION API](https://cloud.google.com/vision/)

### FLOW CHART : 
  [Flowchart](https://drive.google.com/open?id=1cxGXXjdGyshuQ9ZIJultUhBp9IX-Kv1E)

### Example Images

The input for car detection will be taken from PrivateHire focused cam
[image](https://drive.google.com/open?id=1dQVHga0zOSXYjelZ50lrtPYwBbeOxAyh),
[image2](https://drive.google.com/open?id=1LYwOiSnS9seRk53vX_LiZum2aEPpIpgE)

Types of number plates
[Rectangle Plate](https://drive.google.com/open?id=1UuE8lYWhINgKEqtCMMweX8esSMQNjMDD),
[Square Plate](https://drive.google.com/open?id=1YPyjApIZpRrNvWkwiKLIYWk2u_1e3r88)


