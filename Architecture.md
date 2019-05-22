This application is created using Kotlin language and used MVVM architectural pattern. It also used GRPC for HTTP/2 transport to communicate with the API. Main classes for this project are:

## Network configuration
![](https://github.com/manaty/emotion_record/blob/master/screenshots/network_config_ss.png)

This activity purpose is to configure/test the connection to server host and port. Once set, the host and port will be used for the entire session of the app.

## Headset configuration and session create
![](https://github.com/manaty/emotion_record/blob/master/screenshots/splash_screen_ss.png)

This activity will let the user choose which headset he/she will be using and will create a session for the application.

## Main 

![](https://github.com/manaty/emotion_record/blob/master/screenshots/main_ss.png)

This activity is the main page for the application. In this activity user can see the status of their connection to the server and also record the experience of the user by tapping the buttons.

There are four status icons:

![](https://github.com/manaty/emotion_record/blob/master/app/src/main/res/drawable-mdpi/server_on.9.png)
Green server icon indicates that the connection of the app and the server is good. 

![](https://github.com/manaty/emotion_record/blob/master/app/src/main/res/drawable-mdpi/server_off.9.png)
Red server icon indicates that the connection of the app and the server is lost/interrupted.

![](https://github.com/manaty/emotion_record/blob/master/app/src/main/res/drawable-mdpi/headset_on.9.png)
Green headset icon indicates that the connection to the headset is good.

![](https://github.com/manaty/emotion_record/blob/master/app/src/main/res/drawable-mdpi/headset_off.9.png)
Green headset icon indicates that the connection to the headset is lost/interrupted.

For the buttons, these are used to track the experience of the user. Once tapped, the application will pass the selected data experience to the server.

