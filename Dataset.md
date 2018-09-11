# S.NO: 1
# Dataset Name: Lost_Numberplate_Dataset
## Author name:
## Date of creation:
### Dataset Size: 
### Number of Data:
### Classifications of data. (number of data in each classification) 
### URL for data:
### Example image

# S.NO:2 
## Author name:
## Dataset Name: Kat_IN_CAM
## Date of creation: 2/9/2018
### Dataset Size: 35.3 MB
### Number of Data: 232
### Classifications of data. (number of data in each classification) : 
* Rectangle = 145
* Square = 87

### URL for data: https://drive.google.com/open?id=1QXIy7PcxCyCxBWxXmGSUvxEJF-P89lSy
### Example image
![image](https://drive.google.com/open?id=159QjsSfwqBtlxp0XNvzzwBy9UWaaKjdg)

### MODEL ONE
Total number of images=324
* Rectangle=159
* Square=165
Image size:
* width = 1116 pixels
* Height = 898 pixels
Model_Used=ssd_mobilenet

Training steps=52000

Model is trained by tensorflow

Works well for Incam but it fails for outcam, because for training the outcam images is not given. So this model can applicable for only incam and not suitable for outcam.

The model has been tested for [34](https://drive.google.com/open?id=1HZR6MySVJ7GMAiUImk4UPKmIfxH0QAXs) images and passed [32](https://drive.google.com/open?id=1bFfZFDSPI9LERSFgIvFyB1wDle2_kWNY) images it almost gives 90% accuracy. The test results can be found [here](https://drive.google.com/open?id=15XjrtYbAD-aiMCwSJ6gGXtEZxzHAWxVH) 

### MODEL TWO
This model is going to create for outcam with the specification mentioned below

Number of images=324(Good clarity with good Annotation)

Image size:
* width = 1116 pixels
* Height = 898 pixels


Model_Used=ssd_mobilenet

Training steps=52000

Model is trained by tensorflow

This model must gives the same result which given by incam model to the images taken from outcam. 