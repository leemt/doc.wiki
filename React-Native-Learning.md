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


