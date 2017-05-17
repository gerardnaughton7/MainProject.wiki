# Design and Architecture

## Design

The design for my app was based on most buy and sell business model apps. The App i would use the most which would be similar to mine would be DoneDeal. Using this as a base I worked out the functionality i needed and then the pages i would need to do it. 

When creating my first design choice was choosing ionic 2. Ionic have been around a while now and i have used ionic 1 before. The framework for ionic 1 was good but it needed some work. With ionic 2 i found their new folders layout and introduction of angular 2 and typescript to be great. Their pages folders each containing their own ts scss and html file visually helps you see how all the elements link together. Also how ionic 2 allows you to simply import your specific services into your ts file is great. To learn more about Ionic 2 visit this [link](https://www.toptal.com/ionic/ionic-1-vs-ionic-2-key-differences)

As in ionic 1, ionic 2 allows you to start with a blank template or one of your choice. For my app i chose the Tabs template. This would be the base of my app. 

From looking at the functionality of other buy/sell apps i found out what functionality i would need:

* View ads and ads details
* Create Ad
* View users Ads
* Delete Ad
* Update Ad
* Sign up
* Log in
* Log out

From here i was able to work out the pages i needed for my app and match the functionality to each one:

* Books Page - list of books for sale/exchange.
* Books-detail Page - If book was tapped on books page it would lead you to this page with that books details.
* Create Ad Page - Would display a form for details of book and then create the ad. Page only available if you are a logged user.
* My Ads Page - Available if logged in and will show the users ads.
* My Ad Details Page - If the user clicks an Ad in their My Ads Page will go to this page display the ad details and giving them the option to delete or update Ad.
* Update Ad Page - Here you can change the details for this specific ad
* Sign up Page - Allows a new user to sign up. Contains a form and when submitted the user will be able to log in and create ads.
* Log in - If user has signed up already, they can log in with their email and password
* Menu Page - was created for navigation to My-Ads Page, Log in Page and Sign in Page. Also to allow users to Log out with log out button.
* About Page - Was created to inform the user what the app did and gave them a link to my github if they would like to learn more.

From my Tabs template i decided to make my 3 main tabs the Books Page, Create-Ad Page and the About Page. Each of these would have a Menu button which would bring the user to the menu page to navigate further and to logout. 

## Architecture

### The App
The Architecture for ionic 2 is very simple and makes it a very popular choice. I will try to explain in my own words how i see the Architecture of my App.

With Ionic 2 each page contains 3 files, a ts, scss and html. Scss controls the look of the html file. Most important is the ts and html file. In our App folder we have a service folder. In here we create our different services for each html/ts. This Service will communicate with our database and our ts file.

#### HTML

In the html we have the view of our page. For example it could be a list of items or a form for Sign up to a app.
Using angular the html pages communicates with its ts file supplying or taking information depending on the situation.

Here is a example of code in one of my html files/Views:
```
  <ion-list>
      <!--angular2 syntax which allows us to loop through the objects-->
      <ion-item *ngFor="let book of books" (click)="bookSelected($event, book)">
        {{book.Title}}
      </ion-item>
  </ion-list>
```
This gets the objectarray from the ts file and loops though the array displaying the content.

#### ts File

In the ts as you can guess from the name contains typescript code. This is where we communicate to our Html file and also our service. This is sometimes known as your controller. In here I can pull information from the service and manipulate it for the view using functions outlined in the service. I can also call functions in the service for example add, delete, etc. In order to use a service for a ts file you must import the serice at the top of your page. Apart from retrieving and calling functions on data the ts file is also used for navigation and performing various functions that the view may require.

Here is a example of some code in one of ts files:

```
//will run everytime view is opened and bring in all books from the service
  ionViewWillEnter(){
    this.bookService.getbooks().subscribe(books => {
      this.books = books;
    });
  }
```
In this example you can see the ts file calling its bookService function getBooks and putting it into a books Array.

#### Services

Services are also coded in typescript. In here is where i communicate with my database. the service uses specific http requests such a get, post, put and delete. Using my specific URL for my mLab database table and a unique api key i can access my database.

Here is a example of some code in one of my services:

```
constructor(http:Http){
        this.http = http;
        this.apiKey = 'GSEkjG1w-1Rv5lVRpftyp39Sa_hheO3S';
        this.bookurl = 'https://api.mlab.com/api/1/databases/unibooks/collections/books';
    }
    //return books
    getbooks(){
        return this.http.get(this.bookurl+'?apiKey='+this.apiKey)
            .map(res => res.json());
    }
```
In this example you can see the url and api key used and how the http get request is called and the json data returned.

### The Database (mLab)

The Database I chose for my App was mLab. MLab is a fully managed cloud database service that hosts MongoDB databases. It uses JSON to save objects. MLab provides a free sandbox option and was perfect for my college project. I called my sandbox uniBooks. For my database i needed two Collections(tables):

* Users
* Books

In my Users Collection i would be storing User information such as Name, Address, Phone, Email and Password.
In my Books Collection i would be storing book information such as Name, Author, Seller, description, price and phone.



  