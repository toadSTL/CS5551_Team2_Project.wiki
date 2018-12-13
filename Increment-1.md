# UMKC Parking App Project: Increment 1 #

### Team Details ###

Muhammad Ali

Class ID: 61

Gregory Brown

Class ID: 5

Pravalhika Kampally

Class ID: 22

David Oh

Class ID: 36

### Design of Features ###

We created Wireframes (see below) to base the design of our UI on.

![WireFrames](https://raw.githubusercontent.com/toadSTL/CS5551_Team2_Project/master/Increment1/documentation/docs/WireFrame.png)

Additionally Created UML Class and Sequence Diagrams (below) to guide the implementation of features.

![UML Class Diagram](https://raw.githubusercontent.com/toadSTL/CS5551_Team2_Project/master/Increment1/documentation/docs/Parking%20(1).jpg)

![UML Sequence Diagram](https://raw.githubusercontent.com/toadSTL/CS5551_Team2_Project/master/Increment1/documentation/docs/Project%20sequence%20diagram.jpg)

### Implementation ###

We created a testUMKCParkingApp using Ionic 3.  In the deployment section, you can see it being tested in chrome and android; happily it is a functioning hybrid app.  However not all of the functionality we aimed to finish for increment 1 is implemented.  Below is the functionality of the login page.  The Sign In button is fully functional, as all it is intended to do is redirect the user to the Sign Up page.  However the Login button simply lets any user through to the content regardless of whether they even input an 'ID' and 'Password'.

```TypeScript
  public login(){
    if(true){
        this.goToHome();
    }else{
    
    }
    
  }
  
  public goToSignUp(){
    this.navCtrl.push(SignUpPage);
  }
  
  public goToHome(){
    this.navCtrl.push(HomePage);
  }

```

Ultimately our goal is that users will be able to login via OAuth 2.0 or by calling for validation from our server, which will check their credentials against a list of signed up 'Users'.  These Users make up one of the three major parts of our DB scheme.  Below is an out line of the DB schema:

#### Users ####

id

name

umkcId

#### ParkingLots ####

id

name

maxNumber

group

type

#### Availibility ####

id
 
parkingLotId

userId

timeReported

availability

In our current app all three of these are implemented under 'assets/data/' as .json objects.

And on the "Home" page we perform a http.get() call to the parking list.  To do this we implement interfaces which for Lot and LotList

```TypeScript
/**
 * Interface for a single lot entry
 */
export interface Lot {
    id:         number,
    name:       string,
    maxNumber:  number,
    group:      number,
    type:       string
}

/**
 * Interface for a list of Lot entries 
 */
export interface LotList {
    lots: Lot[];
}
```

Then in the constructor for the home page we populate the a lot list

```Typescript
    lotList: LotList;
    aList: AvailabilityList;

  constructor(public navCtrl: NavController, public http: HttpClient, 
                private alertCtrl: AlertController) {
    this.loadLots('assets/data/lots.json');
    this.loadAvailability('assets/data/availability.json');
  }
...
    loadLots(filePath: string) {
        return this.http.get<LotList>(filePath).subscribe(
            data => { 
                this.lotList = data; 
                console.log(data); // works
            }
        );
    };
    
    loadAvailability(filePath: string){
        return this.http.get<AvailabilityList>(filePath).subscribe(
            data => { 
                this.aList = data; 
                console.log(data); // works
            }
        );
    };
    
    displayAvailability(){
        let alert = this.alertCtrl.create({
            title: 'Test',
            subTitle: '10% Spaces Available',
            buttons: ['Dismiss']
        });
        alert.present();
    
    }
```

As you can see we also collect the availability 'dummy' information we provided, however this information is not yet what is displayed via the displayAvailability() function.  We are still working on the logic for that function.

### Deployment ###

We tested our testUMKCParkingApp in Chrome and Android. Below are the screenshots for Chrome

![Login Page Chrome](https://raw.githubusercontent.com/toadSTL/CS5551_Team2_Project/master/Increment1/documentation/chrome_2018-09-28_22-37-18.png)

![Parking Lot List "Home" Page Chrome](https://raw.githubusercontent.com/toadSTL/CS5551_Team2_Project/master/Increment1/documentation/chrome_2018-09-28_22-37-23.png)

![Testing displayAvailability() function Chrome](https://raw.githubusercontent.com/toadSTL/CS5551_Team2_Project/master/Increment1/documentation/chrome_2018-09-28_22-37-26.png)

<img src="" alt="" width="250"/>

And below are screenshots from testing in chrome.

<img src="https://raw.githubusercontent.com/toadSTL/CS5551_Team2_Project/master/Increment1/documentation/Screenshot_2018-09-28-22-32-01.jpg" alt="Login Page Android" width="250"/>

<img src="https://raw.githubusercontent.com/toadSTL/CS5551_Team2_Project/master/Increment1/documentation/Screenshot_2018-09-28-22-32-38.jpg" alt="Sign Up Page Android]" width="250"/>

<img src="https://github.com/toadSTL/CS5551_Team2_Project/blob/master/Increment1/documentation/Screenshot_2018-09-28-22-32-15.jpg" alt="Login Page Active Android" width="250"/>

<img src="https://raw.githubusercontent.com/toadSTL/CS5551_Team2_Project/master/Increment1/documentation/Screenshot_2018-09-28-22-32-23.jpg" alt="Parking Lot List Home Page Android" width="250"/>

<img src="https://raw.githubusercontent.com/toadSTL/CS5551_Team2_Project/master/Increment1/documentation/Screenshot_2018-09-28-22-32-28.jpg" alt="Parking Lot List Test displayAvailability() function Android" width="250"/>

### Project Management ###

In zen hub we created several issues for increment 1, however it us not totally clear at time of writing, which issues have been completed and which have not.

![Issues for Increment 1](https://raw.githubusercontent.com/toadSTL/CS5551_Team2_Project/master/Increment1/documentation/Issues.png)

For example there is a login page, which almost looks like it is functioning, however the login, button does no validation of user credentials.  Nonetheless we have included an image of the burndown chart from zenhub (below).

![Burndown for increment 1](https://raw.githubusercontent.com/toadSTL/CS5551_Team2_Project/master/Increment1/documentation/burndown.png)

More relevantly, below is a description of the accomplishments of this increment:
* created wire frames (David) and UML Class and Sequence Diagrams (Pravalhika) to guide implementation
* created Database Schema for data to be used by this app (David)
* created .json data and populated with 'dummy' data for testing (David & Greg)
* Implemented UI using Ionic3 based on wireframes (Greg) (see testUMKCParkingApp, in code)
* Created 'dummy' functions in testUMKCParking app (Greg)
* Coordinated collection of project data (Pravalhika)
* created AWS for this project, on which we hope to implement a mongodb which will store data about parking lots and availability per the Database Schema (Muhammad)
* developed Oaugth 2.0 login using firebase (Muhammad)

Furthermore below is a list of issues with the existing code, which will serve as a basis for the backlog for increment 2:
* Login function does no validation (need to incorporate OAuth 2.0 login and signup=>mongoDB for sign-in without OAuth 2.0)
* Need to consider how to obfuscate password information in our database (suggest hash/salt)
* Review and Finalize DB Schema and implement DB on server (AWS)
* Actualize displayAvailability() function and create function to enable users to provide availability information
* Coordinate Communication between app functions and server
* Implement Home Page as Map of parking lots rather than list

Generally our team communicated well and made effort towards implementing the project.

It seems like implementing the sensors will be delayed until Increment 3, but we'll see what we can do.


### Conclusion ###

This app doesn't do too much yet, but it is a start toward the UMKC Parking App we are going to make for this project.

### References ###

[Ionic 3 Documentation](https://ionicframework.com/docs/)

[stackoverflow hide ionic tabs](https://stackoverflow.com/questions/44568816/hide-ionic-tabbar-on-specific-subpages-ionic-3)

[stackoverflow display json in ion-item](https://stackoverflow.com/questions/47952621/displaying-content-of-json-file-in-ion-item-with-ng-repeat)



