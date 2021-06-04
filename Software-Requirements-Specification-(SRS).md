                                            Sign Language Recognition with Machine Learning
                                              Software Requirements Specification (SRS)
                                       Bersu OĞUZ - Öznur ÜSTÜNDAĞ - Batuhan BAYRAKTAR - Numan SÜME
                                     {201611042,201611061,201611007,201615047}@student.cankaya.edu.tr

                                          Department of Computer Engineering, Çankaya University
                                                       30 December 2020 / Version 1.3

***
# **Table of Contents**

* [Change History](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#change-history)
* [Preface](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#preface)
* [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#1introduction)
  * [Purpose](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#11--purpose)
  * [Scope](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#12--scope)
  * [Definitions, Abbreviations, Acronyms](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#13--definitions-abbreviations-acronyms)
  * [References](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#14-references)
  * [Overview](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#15--overview)
* [Overall Description](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#2overall-description)
  * [Product Perspective](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#21--product-perspective)
    * [External System Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#211-external-system-interfaces)
    * [User Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#212-user-interfaces)
    * [Hardware Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#213-hardware-interfaces)
    * [Software Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#214-software-interfaces)
    * [Communication Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#215-communication-interfaces)
    * [Memory Constraints](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#216-memory-constraints)
    * [Operations](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#217-operations)
  * [Product Functions](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#22--product-functions)
  * [User Characteristics](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#23--user-characteristics)
  * [Constraints](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#24--constraints)
  * [Assumptions and Dependencies](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#25-assumptions-and-dependencies) 
  * [Apportioning of Requirements](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#26-apportioning-of-requirements)
* [Specific Requirements](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#3specific-requirements)
  * [External Interface Requirements](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#31--external-interface-requirements)
  * [Functional Requirements](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#32--functional-requirements)
    * [Image-to-Sound / Text Conversion Functions](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#321-image-to-sound--text-conversion-functions)
    * [Text to Image Conversion Functions](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#322-text-to-image-conversion-functions)
    * [Common Functions](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#323-common-functions)
  * [Performance Requirements](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#33--performance-requirements)
  * [Security Requirements](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#34--security-requirements)
  * [Design Constraints](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#35--design-constraints)
  * [Software System Attributes](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#36--software-system-attributes)
  * [Other Requirements](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#37--other-requirements)
* [References](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Sign-Language-Recognition-with-Machine-Learning/wiki/Software-Requirements-Specification-(SRS)#4references)



***


# **Change History**

The first version of this document was prepared on 11 November 2020 in accordance with IEEE standards.

The second version was made on December 30, 2020. Changes made to 1000 datasets were updated to 100 datasets. It was decided as the speaker button instead of the microphone button.

The third version was made on March 28, 2021. Changes made to 100 datasets were updated to 50 datasets. It was decided as no button for voice assistant. Changes made mobile to a device that has an internet connection. 

The last version was made on June 04, 2021. Changes made to 50 datasets were updated to 25 datasets. The limitations are added. Grammar and format errors are fixed.


***

# **Preface**

This document contains the sign language recognition with machine learning (SLRWML) Software Requirements Specification (SRS), a project that aims to facilitate communication with deaf people in a web-based environment and enable us to understand them better.

SLRWML SRS has been prepared according to IEEE STD 830-1998, Recommended Practice for IEEE Software Requirements Specifications [1]. This document includes product perspective, functions, user features, requirements, system assumptions, and restrictions.


***


# **1.	Introduction**

The following subsections are an overview of the entire “Software Requirements Specification” (SRS) document.

## **1.1  Purpose**

This document has been prepared to explain briefly what is “Sign Language Recognition with Machine Learning” and why it will be implemented. The required information will be investigated in subsections.


## **1.2  Scope**

Sign language has been being used by people who suffer from hearing loss. These people express themselves with a specific type of language which is called “Sign Language”.[1] Sign language is like the other languages, each region has its own specific sign language like normal language. The common thing in sign language is that; each expression is stated with fingers and some arm movement.

The interest to sign language has been increasing with growing media. Today each TV series, news, and movie have been using sign language to reach deaf people or people who communicate with sign language. Thus, sign language stuff and similar applications have been being used widely nowadays. 

Sign Language Recognition has been providing to convert sign language to written language faster, safely and without human beings. Since it is not feasible technically to convert all media on the internet to written language from sign language, it will be useful to use an algorithm that does the same thing. 

The software that will be prepared may use the dataset that is available on the internet but also it will be needed to generate some dataset. Sign language is used by many people, so it contains small differences for every person, the software should understand the difference and ignore it by machine learning algorithms.  
The objectives of the project are:

•	To convert the sign language that is perceived by the camera to written language.

•	To do the conversion as much as faster.

•	To do conversion truly, namely, it has to ignore expression not related to sign language gestures

•	To store the user's type of speaking and understand words easily from the text.

## **1.3  Definitions, Abbreviations, Acronyms**

AI	Artificial Intelligence
ML	Machine Learning
SLRWML	Sign Language Recognition with Machine Learning


## **1.4 References**

[1] “https://tr.wikipedia.org/wiki/İşaret_dili (Last Access: 30 November 2020)”


##  **1.5  Overview**

This document had been prepared to give clear information about the software that converts sign language to written language. This document includes all technical detail and required specifications for this purpose.


***


#  **2.	Overall Description**

This section describes the requirements for SLRWML. To be easy to understand, this part of the SRS provides a basis for requirements. The detailed definitions are mentioned in chapter 3.

## **2.1  Product Perspective**

SLRWML is an application that has a web interface.
### **2.1.1 External System Interfaces**

Since SLRWML is an independent system, there is no system interface with any other system.

### **2.1.2 User Interfaces**

 SLRWML has 1 user, but there are 2 different interfaces according to the users' request.

Translation From Image To Text Interface
The user interface is designed for everyone. Therefore, the interface should be simple and convenient. In this interface, there is a screen at the bottom of the screen that detects and shows the user's movements, and there is a text box that converts these movements into a written text.

Translation from Text to Image Interface
The user interface is designed for everyone. There is a text box in this interface where you can enter text. At the top is a screen that translates the entry in this text box into sign language.

### **2.1.3 Hardware Interfaces**

**Server Side**

The PC will have a 64-bit architecture. The computer will have a hard disk large enough to hold close to 20 sign language data.

**Client-Side**

Any personal computer that can support any Windows environment with mouse support or run on android devices is acceptable.

### **2.1.4 Software Interfaces**

**Server Side**

The developed application will be accessed using a web browser. Approximately 20 sign language information will be uploaded to a database.

**Client-Side**

The required software product on the client-side is an internet browser that supports at least HTML version 3.2, java enabled, camera-enabled, and any operating system that can run browsers.

### **2.1.5 Communication Interfaces**

The default communication protocol for data transmission between the server and the client is Transmission Control Protocol/ Internet Protocol (TCP/IP). At the upper-level Hyper Text Transfer Protocol (HTTP, default port=80) will be used for communication between the web server and client.

### **2.1.6 Memory Constraints**

SLWML will not use any additional resources. The user's computer running the web browser or android phone must have enough physical memory to run this program.

### **2.1.7 Operations**

The SLRWML operations that users need are explained below.


• Users will first see 2 different translation options. These are image-to-text translation and image-to-text translation. By choosing one of these options, they will be directed to the relevant page.
• On the image-to-text translation page, the user shows the words they want to tell in sign language and the computer detects it, then translates the detected word into text and displays it in the text box.

• On the text-to-image translation page, users type the word they want to tell in the text box. Then, the sign language equivalent of this word is projected as an animation on the display screen.

## **2.2  Product Functions**

The system has 1 different function for 1 different user group:
User: Chooses what kind of translation he wants to do, then writes or displays the inputs requested by the system.


## **2.3  User Characteristics**

There will be 1 types of users: 
User: The user must have a web browser with an internet connection in order to use the SLRWML website.

## **2.4  Constraints**

* The size of the hard disk should be close to 25 data that the system wants to keep in memory.
For image to text translation, there is 6 words which are "güzel", "evet", "sıkılmak", "cevap", "seni seviyorum", "beş".
For text to image translation, there is 18 words which are "ben", "sen", "bugün", "cevap", "çengel", "deli", "demokrasi", "gerekli", "güney", "hoşçakal", "iki", "kirli", "işaret dili öğreniyorum", "merhaba", "rapor", "seni seviyorum", "üç", "yumruk".
* For the image to text translation, there is a delay nearly 15 seconds after camera opening because of the system delay.
* To obtain a good result, the background should be white and the user should wear long sleeve black clothes.

## **2.5 Assumptions and Dependencies**

Each user will have the appropriate hardware and software configuration specified in sections 2.1.3, 2.1.4, 2.1.5.

## **2.6 Apportioning of Requirements**

Language usage requirements such as server type, communication type, and secure connection should be determined. The problems that the user will experience in the application should be determined and appropriate solutions should be produced for them. 


***


# **3.	Specific Requirements**


## **3.1  External Interface Requirements**

There are no external interfaces for this system. 

## **3.2  Functional Requirements**

Assuming there is a pre-existing database of Turkish word and sign language gestures as animation. Users don’t have to sign up or sign in. Applications will be available for everyone.


### **3.2.1 Image-to-Text Conversion Functions**

Devices must have a camera for detection. The gestures which are detected via camera will translate to text messages.

### **3.2.2 Text to Image Conversion Functions**

Users can write it down as text for input. After translation, the output will be shown as animation on the screen. 

### **3.2.3 Common Functions**

There is just one type of user. So, all functions are common

## **3.3  Performance Requirements**


We aim that people can use it in daily life. Because of that, the translation should take less than 5 seconds.

## **3.4  Security Requirements**

The security is provided using HTTPS over SSL protocol for secure communication between the client and the server. Also, secure network protocol TCP/IP protocol in SQL Server will be used.

## **3.5  Design Constraints**

No planning was made about that section.

## **3.6  Software System Attributes**

**Functionality:** Application is designed to translate sign language to human language and human language to sign language.

**Reliability:** Application will work properly on computers. 

**Security:** Users are not allowed to reach the database directly, so data will be saved in this way. User information will not share with 3th party applications.

**Safety:** Safety will be covered by using TCP/IP on the network side.

**Performance:** Translation should take less than 5 seconds.

**Flexibility:** Responsive web design (RWD) will be used in GUI design. RWD is an approach that makes web pages render well on a variety of devices and window or screen sizes.

**Scalability:** Application is designed to cover the needs of all users.

**Portability:** The system works on all operating systems.

**Availability:** As long as there is access to the internet, there will be access to the application without any interrupts.

**Usability:** GUI will be designed to make users comfortable and familiar with the application. Every type of human can easily use applications. GUI will be mapped according to that. 

**Maintainability:** Application will be updated according to coming feedback from users and improving the word database of application. The database will be backed up monthly in case of data loss.


## **3.7  Other Requirements**

Users must have a device that has an internet connection for using the application. For database connection, Devices have to have an internet connection. Users should know basic computer usage.


***


# **4.	References**

[1]	“https://standards.ieee.org/standard/830-1998.html“

[2]	“https://www.cse.msu.edu/~cse870/IEEEXplore-SRS-template.pdf”





