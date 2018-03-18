### Install Chocolatey using elevated privileges cmd (by pressing Windows+X) - https://chocolatey.org/install

cmd

@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"

### installing node and react - https://facebook.github.io/react-native/docs/getting-started.html

choco install -y nodejs.install python2 jdk8

### Install CRNA

initially going to try use CRNA to build the app first instead of official react native, so I can build iOS app on windows

install CRNA - https://github.com/react-community/create-react-native-app

install Expo on the phone - https://expo.io/

### create test app and run it

create-react-native-app my-app

issue around npm 5 not yet supported, try by using - https://github.com/react-community/create-react-native-app/issues/424:

npm install -g npm@4
rmdir/s my-app

create-react-native-app my-app

cd my-app

npm start

I had to disable my vmware network adaptor because it was trying to host the app on the vmware ip address range

###Install UI component - https://docs.nativebase.io/docs/GetStarted.html

npm install native-base --save

node node_modules/native-base/ejectTheme.js

npm install @expo/vector-icons --save

### getting a template module for tab based navigation - https://github.com/pratikm23/Expo-NativeBase-Tab-Boilerplate

download and replace js files

had to move all the js in the component folder and change the path in App.js, FirstTab.js, secondTab.js and about.js to the styles.js for it to work

### install https://github.com/expo/ex-navigation to get things to work

npm i @expo/ex-navigation babel-preset-react-native-stage-0 --save 

### improving productivity 

install vs code with react native extension

npm install flow-bin -g

npm install -g eslint

### navigation, some reading

https://medium.com/handlebar-labs/navigating-navigation-in-react-native-26c7e4690f94
https://medium.com/@ericvicenti/playing-with-react-navigation-and-airbnbs-native-navigation-4e49fc765489
https://stackoverflow.com/questions/44147766/react-navigation-vs-react-native-navigation
https://medium.com/react-native-training/explanation-of-react-native-navigation-wix-with-redux-deabcee8edfc

Seems a lot of opinion that react-native-navigation is the way to go but my choice might be complicated by the fact I am currently using Expo.

###React-Navigation readings
https://reactnavigation.org/
https://hackernoon.com/migrate-from-exnavigation-to-react-navigation-1af661ec5082
https://m.oursky.com/how-we-restructured-our-app-with-react-navigation-98a89e219c26
https://facebook.github.io/react-native/docs/navigation.html

###Research on react + firebase
https://santbob.com/react-native-firebase-authentication-d335071a96ae
https://medium.com/@mosesesan/how-to-build-a-react-native-app-using-firebase-part-1-1210fa206714

###The big question, native app or PWA (progressive web app)
Core of react-native using CRNA = expo, redux, react-navigation, react-native-elements and myabe ant-design-mobile


###pwa example, templates
https://pusher.com/tutorials/pwa-react/
https://github.com/Atyantik/react-pwa
https://github.com/codebusking/react-pwa-guide-app
https://github.com/TarikHuber/react-most-wanted


