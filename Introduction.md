Welcome to the AR-language-education wiki!


# 2021 Graduation Project2 - AR language education application
**This project is a graduation-project,   
and its object is to improve programming skills and ability to cooperate with members.  
We used Java & C#. And our development environments are Android Studio and Unity**


![capture](https://user-images.githubusercontent.com/82637076/145885881-9be702d1-bed3-4688-8c44-de623f8b9d7f.png)

## Background
- **Current situation : Various educational methods combined with various technologies such as VR/AR/AI have been created, and the quality of learning contents is also improving.**

- **Problem : Traditional letter education for infants is simply limited to images or images.**

- **Resolution : Production of AR-based letter learning programs for infants (age 4-7).** 

- **Benefit : It is expected that learning will be fun and easy by stimulating children's interest. (Increase immersiveness & cognitive skill)**


## Contents
![capture](https://user-images.githubusercontent.com/82637076/145889926-ba35bc89-d054-41ac-9512-89779e2163cd.png)  
- **When an explanatory voice is released, the user dictates the word.**

- **User dictates the answer(word) in the air by using “magic pen”(IOT device)**

- **Check the spelling of the word written by user.** 

- **If correct, float the word image as an AR object.**


## Key features 
- **Magic pen : It recognizes its position and movement and transmits what it draws to the device. It is more convenient and free to use the app away from the device. You can write in the air and recognize it.**

- **Hand-writing recognition : It recognizes the user’s handwriting through the camera and checks the spelling.**

- **AR visualization : Display the AR object corresponding to the word written by the user. AR objects can be moved 
through touch or drag.**

## Technology
- **Magic pen**  
Connection with instrument => Bluetooth  
Recognizing the movement of the pen => Acceleration sensor & Gyroscope sensor

- **Hand-writing recognition**  
Google Cloud Vision API recognizes the words that users write down and compares them to the actual words to determine if they are correct.


- **AR visualization**  
AR content is produced using ARCore sdk for Unity.  
AR objects and animations are taken free of charge from mixamo.




## References
[Refer to the Raspberry Pie interface.](https://fishpoint.tistory.com/5306
)

[Bluetooth connection refernece](https://yeolco.tistory.com/80
)

[Development of algorithms that receive separate vowels of initial, neutral, and longitudinal consonants](https://manuscriptlink-society-file.s3-ap-northeast-1.amazonaws.com/kips/conference/2020fall/presentation/KIPS_C2020B0270.pdf )

[Refer to the handwriting recognition program in Korean Git(1)](https://github.com/MijeongJeon/KoreanClassification_Keras_Coreml)

[Refer to the handwriting recognition program in Korean Git(2)](https://github.com/IBM/tensorflow-hangul-recognition/blob/master/README-ko.md)

[Refer to the handwriting recognition program in Korean Git(3)](https://junstar92.tistory.com/154)

[Google Cloud Vision Image Handwriting Recognition](https://cloud.google.com/vision/docs/handwriting?hl=ko#vision-document-text-detection-drest)

[Reference Example [Rakugaki]](https://whatever.co/work/rakugakiar/)

[How to use ARCore sdk for UNITY](https://developers.google.com/ar/develop/unity/quickstart-android)

[The game using sdk](https://www.manomotion.com/create-your-hand-tracking-game/)
## Team members & roles
- **201735626 윤호운** - hannah1258@naver.com
  - **Role : Hand-writing Recognition**  
- **201935042 문혜정** - buty1013@gmail.com
  - **Role : AR visalization** 
- **201935052 박진화** - erinpark001@gmail.com
  - **Role : Magic pen**  
- **201935071 안치현** - april6607@naver.com
  - **Role : AR visualization** 



