                                           Sign Language Recognition with Machine Learning
                                        Test Plan, Test Design Specifications and Test Cases
                                       Bersu OĞUZ - Öznur ÜSTÜNDAĞ - Batuhan BAYRAKTAR - Numan SÜME
                                     {201611042,201611061,201611007,201615047}@student.cankaya.edu.tr

                                          Department of Computer Engineering, Çankaya University
                                                          11.04.2021 / Version 1.0
                                                   Advisor:  Dr. Sibel TARIYAN ÖZYER


***
# **Table of Contents**



***


# **1. INTRODUCTION**

## **1.1 Version Control**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/test1.PNG)

## **1.2 Overview**

The application of the Sign Language Recognition with Machine Learning Project will be tested in different ways in this document.The main tests are related with the translating sign language to Turkish and also Turkish to sign language. Application interface’s main features also will be tested like whether buttons work or not properly.

## **1.3 Scope**

This document will include some features that will be tested to check whether the software works like desired.The features of the software will be tested like explained in the following sections.

## **1.4 Therminology**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/test2.PNG)


***


# **2. FEATURES TO BE TESTED**

All main functions that are mentioned at SRS and SDD documents of our project will be tested. 

## **2.1 Translate Sign Language to Turkish(SLT)** 

This function is in charge of translating sign language to Turkish. We basically aim to translate gestures to Turkish words correctly.

## **2.2 Translate Turkish to Sign Language(TSL)**

This function is opposite of the first function. The purpose of that function is translating Turkish words to sign language graphically.

# **3. FEATURES NOT TO BE TESTED**

The technical thing related to the computer’s hardware will not be tested. The hardware features like whether the camera works or not, the computer works or not, the internet connection works properly or not and similar things will not be tested during the test case because it is out of the scope of the project.


***


# **4. ITEM PASS/FAIL CRITERIA**

The working condition of the buttons will be tested without any error. The buttons must work properly, if any of the buttons will not work the test will be considered as failed criteria. The images which were taken by camera will be investigated also properly. The images must be read correctly by the software also.

## **4.1 Exit Criteria**

If the following conditions are satisfied, the exit criteria will be achieved.

* All test cases are executed

* All buttons work properly

* 90% of images are read properly.


***


#  **5. REFERENCES**

[1] IS502_Group1_SRS_V2.0, December 12, 2009


***


#  **6. TEST DESIGN SPECIFICATIONS**

## **6.1 Graphical User Interface (GUI)**

### **6.1.1 Subfeatures to be Tested for Home Page**

**6.1.1.1 ‘Metinden Görüntüye Çeviri’ Button (GUI.MGC_BTN)**

The user should press the 'Metinden Görüntüye Çeviri' button to translate from written language to sign language. Thus, it is directed to the page where the translation will be made.

**6.1.1.2 ‘Görüntüden Metne Çeviri’ Button (GUI.GMC_BTN)**

### **6.1.2 Subfeatures to be Tested for Translation From Text-to-Image Page**

**6.1.2.1 'İşaret Dili Çevirisi' Button (GUI.IDC_BTN)**

When the user presses the 'İşaret Dili Çevirisi' text at the top of the page, it returns to the home page.

**6.1.2.2 Data Screen Showing Sign Language (GUI.DS)**

The screen here is the one where the sign language corresponding to the text entered by the user is displayed.

**6.1.2.3 Text Box to Enter Text (GUI.TBE_BTN)**

The user should type the text that wants to translate into sign language in this box.

**6.1.2.4 ‘Çevir’ Button (GUI.CB_BTN)**

It is the button that gives the order to translate the text entered in the text box into sign language.

### **6.1.3 Subfeatures to be Tested for Translation From Image to Text Page**

**6.1.3.1 'İşaret Dili Çevirisi' Button (GUI.IDC_BTN)**

When the user presses the 'İşaret Dili Çevirisi' text at the top of the page, it returns to the home page.

**6.1.3.2 The Screen That Takes the Webcam View (GUI.SWV)**

It is the screen where hand movements corresponding to the sign language are detected by the camera.

**6.1.3.3 Text Box to Showing Text (GUI.TBS_BTN)**

It is the box where the text equivalent of the text corresponding to the sign language is displayed.


***


# **7. Test Cases**

Here list all the related test cases for this feature

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/Testplan3.PNG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/test4.PNG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/test5.PNG)


***


# **8. Detailed Test Cases**

## **8.1 GUI.MGC_BTN**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/testplan6.PNG)

## **8.2 GUI.GMC_BTN**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/testplan7.PNG)

## **8.3 GUI.IDC_BTN**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/test9.PNG)

## **8.4 GUI.DS**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/test10.PNG)

## **8.5 GUI.TBE_BTN**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/testplan11.PNG)

## **8.6 GUI.CB_BTN**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/testplan12.PNG)

## **8.7 GUI.IDC_BTN**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/test13.PNG)

## **8.8 GUI.SWV**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/test14.PNG)

## **8.9 GUI.TBS_BTN**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/test15.PNG)

# **9. Test Results**
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/Test16.png)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/Test17.png)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/Test18.png)

# **10. Summary of Test Results**
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/Test19.png)

We tested 10 cases and all of them executed successfully.

# **11. Exit Criteria**
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/blob/main/Test-img/Test20.png)

We tested 10 cases and all of them executed successfully.