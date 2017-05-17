## What your need to run the App/Create your own

As i have said in my [Technology Page](https://github.com/gerardnaughton7/MainProject/wiki/Technology) I used Ionic 2 to create my app and I used mLab as my database.

## Install requirements for ionic 2

To install ionic 2 we must first install nodejs, npm and Apache cordova.

### Nodejs

To install the Nodejs visit their downloads website [Here](https://nodejs.org/en/download/) and choose the installer for your operating system. After downloading the installer follow the install guide and accept the terms and conditions.

After install is complete test to see if nodejs is on your computer.
Open up the command prompt and enter the following command:
```
// for windows
node -v
//for MAC/IOS
sudo node -v
```

This should return the version of nodejs running.

### NPM

Luckily NodeJs comes with NPM. All we do here is test that it is properly installed by doing a similar command on the command prompt:
```
// for windows
npm -v
//for MAC/IOS
sudo npm -v
```

Again this should return the version of npm running.

### Apache Cordova
Next we install Apache Cordova. This is now super easy with npm. Npm will install our packages, version manage and dependency manage our new packages.
Using the command prompt again type:
```
// for windows
npm install -g cordova
//for MAC/IOS
sudo npm install -g cordova
```
You should now have Apache cordova on your machine

### Ionic 2
Finally we download ionic and we do it the same way we did Apache Cordova.   
Type this command into the command prompt:
```
// for windows
npm install -g ionic
//for MAC/IOS
$ sudo npm install -g ionic
```
You should now be able to run my App or create your own app on your machine.

### How to start a ionic 2 project
For yourself at home to create a new ionic 2 app simply open up the command prompt, cd into the directory you wish to create your app.Then enter the following command:
```
// for windows
ionic start todo blank --v2
//for MAC/IOS
$ ionic start todo blank --v2
```
Ionic start creates the app next is the name of your app in this instance "todo" , then follows the template, we chose the blank template but their is others to avail from and finally we chose the version of ionic --v2.

## mLab

How to create your own sandbox database:

* Visit the mLab [website](https://mlab.com/) and sign up for a new account.
* After verifying your email address, log in and click the "create new" button just below the header.
* This brings you to the Create new Deployment page.
* From here choose a cloud provider and then in the plan section click single node.
* In here you should see a free sandbox with 0.5GB of data.
* Select this and enter a name for your new deployment below.
* Then simply click create new MongoDB deployment and your done.

For more info on mLab visit there website [http://docs.mlab.com/](http://docs.mlab.com/).


