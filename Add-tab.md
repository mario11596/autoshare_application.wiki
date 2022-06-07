# Introduction
Located in the middle of the navigation bar because it represents another crucially important feature of the application, the Add tab allows the user to put their vehicles up for rent. The user navigates through screens (fragments) for adding information about the prices, location, and availability time span, respectfully. As the user enters necessary information, it is stored in a shared view model, the values from which will by entering completion be sent to the server through a POST request.

## Vehicles list screen
🚧 Construction in progress. 🚧
To put a vehicle up for rent, the user must first choose which one. A list of vehicles is gotten by current user ID and put to a recycler view element. By clicking on an element in that recycler view, that vehicle is selected and the user can begin entering its availability details.


## Availability details screens
### Prices screen
This screen is realised through `PriceFragment`, and holds 3 input fields: daily price, daily distance limit, and extra price (the extra price you pay per kilometer if you've exceeded the daily distance limit). All the values are non-nullable, so the "Next" button can be enabled and disabled depending on inputs, which is a functionality realised through key change listeners on the 3 input fields. When enabled, the button turns clickable and becomes red, whereas a disabled button is not clickable and grey.
* Since the prices are listed in HRK and the distance in kilometers, for future work it would be a good idea to adapt those values by user preference and/or location, if the app were to be used worldwide.

### Location screen


### Dates screen

---

# Problems
* There was an issue with changing rent prices and limits, that showed to be caused by a fault at the backend. Initially, an update request could not be sent without also sending a value for vehicle image. Upon resolving this issue, update requests from the frontend functioned normally.

* Still, updating rent prices and limits as parameters of a vehicle is not optimal because that way, a user should not be able to have more than one availability for their vehicle present at any time. If a user were to have multiple availabilities for a vehicle at the same time, they would all have the same price and it would be the price of the most newly made availability.

---

# Issues

---

# Credits
* [Storyset Illustrations](https://storyset.com/)