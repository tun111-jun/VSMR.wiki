Welcome to the VSMR-FrontEnd wiki!✨


# 📸 VSMR 🎶
<img src="https://github.com/tun111-jun/VSMR/assets/101571762/606baca6-d14c-4d96-8553-a29c9bf536fc" width="200"/>
<br/>
*Department of Software, Gachon University, Undergraduate Project (2022-03 ~ 2023-06)*

VSMR means *Visual Sentiment based Music Recommendation*

## Introduction 💡
 A service that recommends music that matches the image based on emotions extracted from the image.

The ***V-A emotion model*** is used to represent the emotions of pictures and music in two-dimensional coordinate values, and recommends music with coordinate values similar to those added by the user.


This repository relates to the development of **Android Application** for the 'VSMR' service.

To see the **Model** of our project, Click [Here](https://github.com/JuHyng/VSMR)


## Overall Architecture 🛠
<img src="https://github.com/tun111-jun/VSMR/assets/101571762/2fd71784-9299-46e0-aa72-54b5dbb11783"/>


## User Guide📚
**1.  Home**
> <img src ="https://github.com/tun111-jun/VSMR/assets/101571762/d68336f7-00bb-4b5e-a575-e7fa3cb3e8f4" width="20%" height="20%"/>

- To Using Our Service, users have to log in or sign up.
<br/>

**2. Sign Up**
> <img src="https://github.com/tun111-jun/VSMR/assets/101571762/f35405ef-201d-412c-89d0-20b9daa0a95e" width="20%" height="20%"/>

- Users need a **complete email address** to sign up for membership.
- A password of at least **6 characters** is required.
- User's account datas are stored in Firebase storage.
><img width="50%" alt="스크린샷 2023-06-17 오후 7 05 48" src="https://github.com/ShinJunYoung/TuneYourArea/assets/90844568/0259d184-d4a1-45f2-84c8-a7582bcc05f7">
<br/>

**3. Sign In**
> <img src="https://github.com/tun111-jun/VSMR/assets/101571762/f095623d-f2d7-4473-944e-abcb2e42b580" width="20%" height="20%"/>

- Users can log in by their ID & Password
- If user forget the password, they can find password.
<br/>

**4. Find Password**
> <img src="https://github.com/tun111-jun/VSMR/assets/101571762/60f03025-329e-4318-aa53-607a1a7adf0f" width="20%" height="20%"/>

- By Entering their ID(E-mail address), users can get recovery email.
<br/>

**5. Upload Image**
> <img src="https://github-production-user-asset-6210df.s3.amazonaws.com/101571762/246592891-3193bf96-006f-4569-9213-2391591a15db.png" width="20%" height="20%"/> <img src="https://github.com/tun111-jun/VSMR/assets/101571762/6bdaff22-36ca-402c-b3e3-ece0986bb53d" width="20%" height="20%"/>

- User can upload their own photos from galleries By just clicking the square zone.
- While getting the result music list from the server, the user's screen plays a rotating star animation.
<br/>

**6. Music Playist**
> <img src="https://github.com/tun111-jun/VSMR/assets/101571762/664b362e-8673-4f01-bdc5-a3a461581fd1" width="20%" height="20%"/> <img src="https://github.com/tun111-jun/VSMR/assets/101571762/86cb1012-3fc5-40c3-9379-bc862bc45055" width="20%" height="20%"/>

- When the user posts a photo and waits for a while, the photo is sent to the server, analyzed, and then a list of music that appears to have a similar emotional aspect is printed on the screen. 
- User can play all of list by clicking 'Play all' button.
- After all the songs in the playlist have been played, a pop-up window appears.
<br/>

**7. Modifiy Playlist**
> <img src="https://github.com/tun111-jun/VSMR/assets/101571762/2ed12990-4619-4c82-b560-98e7dd461a01" width="170"/>

- If the user does not like the recommendation result, user can adjust the recommendation result by clicking the filtering button.
- The user can set which of the **eight emotions('sad', 'excitement', 'anger', 'amusement', 'awesome', 'contentment', 'disgust', 'fear')** user wants to reveal more through the wheel. 



## Using 💻
  - Android Studio
  - Firebase 
  - Youtube Player API

## Manual - Youtube API      
<br/>
1. After downloading the jar file through the url below, add the lib dependency to Android Studio.  
       
<br/>

## https://developers.google.com/youtube/android/player?hl=ko

<br/>

![image](https://github.com/tun111-jun/VSMR/assets/74485630/c9235f94-afc6-4fd8-a526-53c499483225)

<br/><br/>

2. Obtain internet permission by adding to AndroidManifest.xml file.

```
<uses-permission android:name="android.permission.INTERNET" />
```
<br/>

3. Issue an API key through the url below. Check the following process.

<br/>

## https://console.cloud.google.com/apis/credentials?project=single-kayak-365408
<br/>

- Create user credential
<br/>

![image](https://github.com/tun111-jun/VSMR/assets/74485630/99bc28e7-4d64-4105-bc4c-69c2cd5a6a81)

<br/>

- Check your API Key

<br/>

![image](https://github.com/tun111-jun/VSMR/assets/74485630/cf51a092-0843-4758-b458-f4b761c6e03a)

<br/>

- additional settings

<br/>

![image](https://github.com/tun111-jun/VSMR/assets/74485630/1a46290b-1b01-4adf-9b28-161d226a9441)

<br/><br/>

### For <u>*package name*</u> use your project package name.

### <u>*SHA-1 certificate digital fingerprint*</u> is verified by the method below.

<br/><br/>

![image](https://github.com/tun111-jun/VSMR/assets/74485630/13454079-805f-49b6-a7b2-3c881a7ec1e3)

<br/>

**Check the console**

<br/>

![image](https://github.com/tun111-jun/VSMR/assets/74485630/bfbbf67e-9eae-4b4e-b6b0-a575c52d48c9)

<br/>

**If necessary, save after setting the API call limit**

<br/>

![image](https://github.com/tun111-jun/VSMR/assets/74485630/e0595d79-b5bf-4b68-8a0e-2a160d2ccd1c)

<br/>

<h2> Now use your <u>API key</u> to enjoy your music! </h2>

<br/>

## AI API 🫧
We made an AI API! -> Click [Here](https://github.com/JuHyng/VSMR/tree/main) to use.


## Reference 📄
- 