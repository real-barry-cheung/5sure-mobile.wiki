# Backend 

## Technical Details

We decided to go to with Node.js for our webserver since that is what the team was most comfortable with setting up. 

For the database, we wanted to have something that was performant and scalable, so we went with Postgres and we used Postico for our DB client as that made it easier for us to see changes to the DB and test our code locally.

The packages we used were node-pg to integrate and express js for server.

Almost all of our code was written manually, we just used [this example](https://expressjs.com/en/starter/hello-world.html) while setting up.

To debug, we used Stackoverflow.

## Overall layout 

Our backend consists of two directories:

./webserver 
 - this directory contains a core component of our application. This is the backend webserver that handles API requests from the mobile app and the dispatcher website. It also interfaces with the database to store/update data according to the API.
 - ./server.js
    - the main server code is in server.js, which uses express to stand up the web server and handle API requests as they come in
- ./db
    - this directory contains one file, index.js, which is used to export functions to interface with the postgres database to the webserver

./database
- ./database-init.sql
  - This file is used to instantiate a database on someone's computer by creating the associated table
- ./node-pg-poc/
   - This was intial proof of concept for node integration with postgres. This work served as the starting point for the db/index.js in the webserver directory.

## Database 

We have the following 3 tables in our DB:

* rides - This is the table to store data about each active ride (i.e rides that have not been completed). Once a rider requests a ride, an entry is created for them in this table. Each row of this table has the following data:
    * sunetid - This stores the sunetid (numeric) of the rider who has requested a ride. This has type 'text' and is also the Primary Key of the table.
    * name - This stores the full name of the rider. This has type 'text'.
    * phoneNumber - This stores the phoneNumber of the rider. This has type 'text'.
    * start - This stores the name of the location the rider wants to be picked up at. This has type 'text'.
    * destination - This stores the name of the location the rider wants to be dropped at. This has type 'text'.
    * rider_password - This stores the password for the ride (for security purposes). This has type 'text'.
    * driver - This stores the name of the driver who would be driving the rider. This has type 'text'.
    * num_passengers - This stores the number of passengers the rider has requested the ride for (needed by 5-SURE to make carpools). This has type 'int'.
    * order_time - This stores the time at which the ride has been ordered/requested by the rider. This has type 'int'.
    * eta_minutes - This stores the ETA (in minutes) of when your driver would come to pick you up. This has type 'int'.
    * status - This stores the status of your ride (Requested, Driver Assigned, In Progress or Completed). This has type 'text'.

* drivers - This is the table to store data about each driver. Each row of this table has the following data:
    * sunetid - This stores the sunetid (numeric) of the driver. This has type 'text'.
    * name - This stores the full name of the driver. This has type 'text'.
    * phoneNumber - This stores the phoneNumber of the driver. This has type 'text'.
    * rider_sunet - This stores the sunet (numeric) of the rider who is currently assigned to this driver. This has type 'text'.

* user_credentials - This is the table to store the details of each rider(user) account. Each row of this table has the following data:
    * sunetid - This stores the sunetid (numeric) of the rider. This has type 'text'.
    * name - This stores the full name of the rider. This has type 'text'.
    * phoneNumber - This stores the phoneNumber of the rider. This has type 'text'.
    * email - This stores the email (stanford email) of the rider (also their login email for their 5-SURE account). This has type 'text'.
    * password - This stores the password of the rider's 5-SURE account. This has type 'text'.


## API endpoints 

We have the following API endpoints:

*  /ride_requested - This is a POST request that gets called once a user requests a ride. This creates an entry in our rides database for the user with all the other information (destination, origin, num passengers etc.) that has been sent to it in the request body. Some details liek driver name are assigned as TBD as that gets decided later. This deals with the rides table.
* /driver_assigned - This is a POST request that gets called once a driver needs to be assigned to a ride. The driver name is updated from TBD to the name of the driver that has been assigned (and the ETA is also updated accordingly). The request body includes the sunetid of the rider, the driver name and the updated ETA. This deals with the rides table.
* /ride_status_update - This is a POST request that gets called when the status of a ride needs to be updated. A ride can have different statuses (Requested, Driver Assigned, In Progress, Completed). The request body includes the sunetid of the rider and the updated status. If the updated status is completed, then the ride entry is deleted from our rides table. This deals with the rides table.
* /get_all_rides - This is a GET request that is used to get all the entries of the rides table.
* /get_ride_info - This is a POST request that is called when we want to get the details of a specific ride (a specific entry in the rides table). The body of the request has the sunetid of the rider we need the information for.
* /get_unassigned_rides - This is a GET request that is used to get the details of all the rides that do not have a driver assigned to them yet (i.e the status is Requested). This deals with the rides table.
* /get_assigned_rides - This is a GET request that is used to get the details of all the rides that have a driver assigned to them yet (i.e the status is Driver Assigned). This deals with the rides table.
* /get_in_progress_rides - This is a GET request that is used to get the details of all the rides that are in progress (i.e the status is In Progress). This deals with the rides table.
* /get_drivers - This is a GET request that is used to get all the entries of the drivers table.
* /get_driver_info - This is a POST request that is called when we want to get the details of a specific driver (a specific entry in the drivers table). The body of the request has the sunetid of the driver we need the information for.
* /update_driver_rider - This is a POST request that gets called once a rider needs to be assigned to a driver. The request body includes the sunetid of the rider and the driver. This deals with the drivers table.
* /update_eta - This is a POST request that is called incase the ETA for a ride needs to be changed (at a time other than assigning the driver). The request body includes the sunetid of the rider we are changing the ETA for and the updated ETA. This deals with the riders table.
* /get_user_creds - This is a post request and it allows for information about a users account to be queried using a sunetid as the key.
* /create_user_creds - This is a POST request that is called to create a user credentials entry at registration time. The request body includes the user credential object fields. This deals with the user credentials table.
* /validate_user_creds - This is a POST request and given an account and password pair, it checks if account actually has the same password (used to authenticate users)


# Mobile App
This section details the technical implementation details and user flows for the mobile app.

## Technical Details
The mobile app was created under the Expo framework using React Native. Starter code for the project was gathered from a previous class project in CS147, which can be accessed [here](https://github.com/mmtovar02/cs147HighFiPrototype). Any documentation relating to built-in React Native components can be found [https://reactnative.dev/docs/getting-started](here.)

This project makes use of the following custom components:
* [ScreenDimensions.jsx](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/components/ScreenDimensions.jsx) -- Scales the UI components across the app, making it responsive to different screen sizes.
### Login
* [CredentialField.jsx](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/components/Login/CredentialField.jsx) -- Comprised of the name of a credential (e.g. "Name") along with a TextField.
* [NavigationButton.jsx](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/components/Login/NavigationButton.jsx) -- Any buttons that lead to a different page are created with this.
* [TextField.jsx](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/components/Login/TextField.jsx) --  A stylized TextInput that has custom props and styling for the Login page.

### Ride 
* [ConfirmationDialogBox.jsx](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/components/Home/ConfirmationDialogBox.jsx) -- A dialog box that can be customized to ask whether the user wants to confirm/cancel a ride.
* [ConfirmationForm.jsx](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/components/Home/ConfirmationForm.jsx) -- Provides an ETA and Ride Password to the user after they have confirmed their ride.
* [Form Field](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/components/Home/FormField.jsx) -- Similar to CredentialField, but with custom styling for the Ride screens.
* [NavigationButton.jsx](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/components/Home/NavigationButton.jsx) -- Similar to the NavigationButton from Login, but with custom styling.
* [RequestForm.jsx](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/components/Home/RequestForm.jsx) -- A form that asks the user for their credentials before allowing them to request a ride.
* [TextField.jsx](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/components/Home/TextField.jsx) -- A stylized TextInput that has custom props and styling for the Ride page.

## Screens
The mobile app is comprised of three main screens: the login home screen, the login/registration flow, and the ride home screen.
### Login Home Screen

The [login home screen](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/screens/Login/LoginHome.js) is where the user can login or register.
![login-home](https://user-images.githubusercontent.com/61335413/227607341-da5352b1-b932-4ea9-94ed-a5935d991545.png)

### Login/Registration Flow
The next screen is the login/registration screen. After the user has clicked the respective button from the previous screen, a conditional prop is sent to the [LoginCredentials.js](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/screens/Login/LoginCredentials.js) screen, which determines what will appear via `getCredentialsVersion`. Each of the fields are implemented via `CredentialField`.

#### Login Flow
If the user has an account, they can log in using their email and password. After they hit "Submit," a request to log in is made to the server using `validateLoginRequest()`.
![login-flow](https://user-images.githubusercontent.com/61335413/227608506-f27b85f6-1a01-450b-aec0-7f0e6d638996.png)

#### Registration Flow
If the user has not yet created an account, they can register by providing their name, email, SUNet ID, phone number, and password. After they hit "Submit," a request to create an account is sent to the server using `sendRegisterRequest()`.
![registration-flow](https://user-images.githubusercontent.com/61335413/227608563-428331ae-065d-4456-8fed-338ee0d976a6.png)


### Ride Home
The [ride home](https://github.com/StanfordCS194/win2023-team19/blob/main/mobile_app/screens/Home/RideHome.js) is where the majority of user interactions occur. UI components on the screen update dynamically via state variables and props when certain buttons are clicked.
![ride-homev2](https://user-images.githubusercontent.com/61335413/227639839-6168b478-fb2c-4176-bb79-f70753365b1b.png)

#### Request Form
Users can enter their details in order to request a ride. This form pops up via a `Modal` component and is contained within `ConfirmationForm`. Each of the fields are implemented via `FormField` and the Submit button is implemented via `NavigationButton`. Other elements are styled within the `ConfirmationForm`.

![request-ridev2](https://user-images.githubusercontent.com/61335413/227640284-8756663c-54b3-413f-af23-ab5bc1288f84.png)

#### Confirm Ride

After the user presses the Submit button, another `Modal` will pop up and house the `ConfirmationDialogBox` component, where the user can either confirm their ride or go back to change their details.

![confirm-ridev2](https://user-images.githubusercontent.com/61335413/227640620-3d882766-2454-4aa7-a929-9b9cb7a300cd.png)

#### Confirmation Form

When the user has confirmed their ride, the `RequestForm` from before changes to a `ConfirmationForm`. Here, the user can see their ETA and is given a ride password, which is shared with the driver when they arrive to pick up the user.
![ride-confirmedv2](https://user-images.githubusercontent.com/61335413/227641090-169263ec-ab00-44bc-9c3d-0d36056ba237.png)

#### Cancel Ride

If the user presses the "Cancel Ride" button, another `Modal` will pop up and house the `ConfirmationDialogBox` component, where the user can cancel their ride.

![confirm-cancellationv2](https://user-images.githubusercontent.com/61335413/227641303-20f353ff-678a-4d12-b756-3ff07fd2715f.png)

# Web App
This section details the various views, user flows, and interactions of our website for the 5-SURE dispatcher. 

### Technical Details
This is a React application that uses React Router to handle navigation between different pages. To begin, we used new-react-app to provide the basic packages and structure needed to implement a web application. The top-level component is the `App.js` component, which provides the structure and organization behind the router. Inside the component, we have a Router component from [React Router](https://reactrouter.com/en/main), which wraps the entire application. The Router component takes care of mapping URLs to specific components, based on the route configuration.

Inside the Router, we have a Routes component that defines the different routes that the application will handle. Each Route component defines a path and the component to render when the path is matched. For example, the first route is defined with path="/", which is rendered at the root URL. When this route is matched, the Home component is rendered. Similarly, we have other routes for Drivers, Rides, Queue, DriverDetail, QueueDetail, RiderDetail, and AssignDriver, which correspond to different pages in the application.

Additionally, we use some common components and style sheets to reduce repetitive code in our codebase. All pages share centralized CSS files, `commonCSS.css` and `commonDetailCSS`. Also, the `Header.jsx` component is a common component used in all pages to display a back button to the previous page as well as the page title. This implementation allows us to ensure that all our pages stay in sync as updates are made throughout the codebase.

Finally, we have a NavigationBar component that is rendered at the side of the page. This component provides navigation links to the different pages in the application.

## Home 
This is the landing page of the website. The 5-SURE operator is able to navigate to the Driver Page, In-Progress Rides Page, and In Queue Page. These are the key actions we identified in our user interviews and user tests with 5-SURE operators. 


![194-home](https://user-images.githubusercontent.com/72578141/226171468-6d9018fb-c396-4919-a882-415f14e5d48f.png)


### Technical Details
When `path="/"`, the `Home.jsx` component is rendered as a div element that wraps the Header component and a list of links to different pages in the application. Each link is rendered as a [Link component](https://reactrouter.com/en/main/components/link). The list of links includes "Drivers", "In-Progress Rides", and "In Queue", which correspond to the `/drivers`, `/rides`, and `/queue` paths. 


## Drivers Page
After clicking on the "Drivers" button from either the Home page or the side navigation bar, users will be shown information about the current drivers on shift (left). If the driver's name is clicked, more of the driver's information is displayed (right). The back button will navigate back to the Home page. 


![194-drivers](https://user-images.githubusercontent.com/72578141/226200413-7d174700-3f89-4295-8ab6-30a618ae3e19.png)


### Technical Details
When `path="/drivers"`, the `Drivers.jsx` component is rendered (left). When the component first mounts (in `componentDidMount()`), the list of drivers is fetched from the backend using [Axios](https://axios-http.com/docs/intro) (in `getDrivers()`). Each driver in the list is rendered as a div element that contains a Link component with the driver's name, linking to `path="/drivers:driverId"` where the driver's Stanford SUNet ID is passed as a parameter. With the implementation of our `DriverDetail.jsx` component (along with the rest of our detail components), we use dynamic linking to pass the sunet ID parameter to the component, then use a React Hook to obtain the sunet ID in the component.

At this path, the `DriverDetail.jsx` component is rendered (right). Similarly to the `Drivers.jsx` component, driver information is fetched from the backend with Axios upon mounting in `componentDidMount()` and `getDriverDetails()` and displayed.     

## In Queue Page
After clicking on the "In Queue" button from either the Home page or the side navigation bar, users will be shown a list of all the requested (yet unassigned) rides. The back button will navigate to the Home page. 


![194-queue-1](https://user-images.githubusercontent.com/72578141/226200468-af920580-49d4-4818-90e6-476b69309835.png)


If a student's name is clicked, more of the student's personal and ride information is displayed (left). There is also an option to assign the ride to a driver. After the "Assign" button is clicked, the user is prompted to select a driver to assign the ride to (right). Only drivers who do not currently have a rider are available to select. If a driver is selected, the website will navigate to the "In-Progress Rides" page. The back button will navigate back to the initial "In Queue" page. 


![194-queue-2](https://user-images.githubusercontent.com/72578141/226200531-4bdf2c94-2f78-4d69-8f7c-82e2651b426c.png)


### Technical Details
When `path="/queue"`, the `Queue.jsx` component is rendered (top). When the component first mounts, the list of unassigned rides is fetched from the backend using Axios (in `getDrivers()` and `componentDidUpdate()`). Each student, referred to as a "rider", in the list is rendered as a div element that contains a Link component with the rider's name, linking to `path="/queue:riderId"` where the rider's Stanford SUNet ID is passed as a parameter. 

At this path, the `queueDetail.jsx` component is rendered (left). Following this same pattern, rider information is fetched from the backend with Axios upon mounting in `componentDidMount()` and `getDriverDetails()` and displayed. 

If the assign button is clicked, now `path="queue/assign/:riderId"` and the `AssignDriver.jsx` component is rendered (right). The list of available drivers is displayed using `getDrivers()`. When a driver is clicked, it triggers the `assign()` function which takes the `driverId` and `riderId` as parameters to mark the ride as IN PROGRESS on the backend.

## In Progress Rides Page
After clicking on the "In-Progress Rides" button from either the Home page or the side navigation bar or assigning a ride from the "In Queue" page, users will be shown a list of all of the drivers and their ride statuses (left). If the driver/rider name button is clicked, more details about the ride will be displayed (right). The 5-SURE operator must also indicate that the driver has arrived at the correct pickup location (map icon), which will notify the rider that their ride is there to pick them up. When the driver has arrived at the correct drop off location, the 5-SURE operator must indicate that they have completed the ride (check icon) to remove it from the queue and assign the next ride to the driver. 


![194-in-progress-1](https://user-images.githubusercontent.com/72578141/226200573-0c34e3e7-3080-43b3-acb0-07ac429b98f2.png)


If either of these buttons is pressed, a confirmation popup safeguards against accidental misclicks. The 5-SURE operator must either click "Yes" to confirm, or click on the "Exit" button to cancel their action. After marking a ride as complete, the operator is free to assign the driver another ride from the "In Queue" page. 


![194-in-progress-2](https://user-images.githubusercontent.com/72578141/226200597-30b11812-680c-4df0-b768-b4969dcb35ea.png)


### Technical Details
When `path="/rides"`, the `Rides.jsx` component is rendered (top left) which displays all drivers and their ride status following the same pattern as all previous pages with `componentDidMount()` and `getRides()`. `Rides.jsx` differs from the other components as it initializes additional state variables (`show`, `driverButton`, `riderButton`, `driverNameButton`, `modalText`, `modalType`) to handle the logic of displaying the confirmation popups (bottom left and right) when the "arrived" and "dropped off" buttons are clicked.  On click, `toggleModal` is called to set the state variables such that the updated driver ID, rider ID, driver name, text to display, and which button was clicked, the parameters of the function, may be passed to the `Modal.jsx` component as props. `toggleModal` is also passed as a callback function to `Modal.jsx` to allow it to close the popup when the user clicks on the close button.
 
`Modal.jsx` accesses the aforementioned variables via props. The type of confirmation determines whether to mark a ride as “IN PROGRESS” or “COMPLETED” in the backend when `completeRide(riderId, driverId)` is called when “Yes” is clicked. If the exit button is clicked, `toggleModal` is called, setting `show` to `false` and closing the modal. 

When `path="/rides/:driverId"`, the `RiderDetail.jsx` component is rendered. Since the driver ID is passed as a parameter, we first access the driver's information in `getRiderSunet()` to obtain the rider ID. We then fetch the rider's information `getRiderDetails(riderId)` and display this data when rendering. 