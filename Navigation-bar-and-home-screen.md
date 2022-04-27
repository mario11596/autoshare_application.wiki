#  Introduction

Autoshare's home screen is the core of the application. Once logged in, the user starts using the application from this screen. It binds the app toghether and serves as an access point for all of its features.


# Tab navigation
The home screen contains 5 tabs, each of which represent a core feature of the app. The tabs are:

## Search tab
As the key feature Autoshare is built around, this tab is the first one on the home screen. From there, a user can choose the location and time period for which they wish to perform a search of available vehicles.

When picking a location, a separate location input activity with a search bar and map is opened. It utilises Google's [**AutocompleteSupportFragment**](https://developers.google.com/maps/documentation/places/android-sdk/reference/com/google/android/libraries/places/widget/AutocompleteSupportFragment) and [**SupportMapFragment**](https://developers.google.com/android/reference/com/google/android/gms/maps/SupportMapFragment) for an interactive and precise location-picking experience.


## Info tab

The info tab is a place from which a user can access information relevant for their trip, straight from the Autoshare platform. It holds buttons that lead to the following activities:

#### Weather forecast

Weather forecast consists of two screens: 
- an activity where the user can search for and select the location
- a fragment where the selected location's current weather and 7-day forecast is displayed.

Location picking also uses a AutocompleteSupportFragment, and fetches data through [Open Weather API](https://openweathermap.org/api/).

#### Fuel prices
The user can view current fuel prices in Croatia by fuel type and gas station distributor. This data is fetched from [CijeneGoriva.info](https://cijenegoriva.info/CijeneGoriva.aspx) using a custom Jsoup-based scraper.

```kotlin
    suspend fun getFuelPrices(
        fuelPriceSource: String,
        fuelIds: List<String>,
        fuelTypes: List<String>
    ): List<FuelPriceHolder> = withContext(Dispatchers.IO) {
        val doc = Jsoup.connect(fuelPriceSource).get()
        val fuelPriceList: MutableList<FuelPriceHolder> = mutableListOf()

        for (i in fuelIds.indices) {
            val table = doc.getElementById(fuelIds[i])
            val rows = table?.select("tr")

            if (rows.isNullOrEmpty()) continue

            for (j in 1 until rows.size) {
                val data = rows[j].select("td").eachText()
                // Ignoring outdated data from Tifon
                if (data[1].lowercase().contains("tifon")) continue

                if (data[0].lowercase().contains("+") ||
                    data[0].lowercase().contains("plus") ||
                    data[0].lowercase().contains("max") ||
                    data[0].lowercase().contains("class")
                ) {
                    fuelPriceList.add(FuelPriceHolder(fuelTypes[i + 5], data[1], data[2]))
                } else {
                    fuelPriceList.add(FuelPriceHolder(fuelTypes[i], data[1], data[2]))
                }
            }
        }
    }
```
#### Traffic info
This screen will contain current traffic information for Croatia. 🚧 It's construction is in progress. 🚧


## Add tab
Another key feature of the app is making your vehicles available for rent in a certain time frame through add tab, hence this tab is the centermost one.
🚧 Construction in progress. 🚧


## Messages tab
In order for users to discuss any renting details, they can communicate through Autoshare's chat. 🚧 Construction in progress. 🚧


## User tab
Finally, the user can access all details concerning their profile, as well as app-related info, through the user tab. From it, you can navigate to:

#### Personal information
This is the user's profile, providing an overview of personal information and a way to update it. It also lets the user see their ratings as renter or rentee.

#### Cards information
From this tab, the user can view and modify a list of the bank cards they use for Autoshare purchases. Card details are masked according to industry standards.

#### Vehicles
Similarly to cards, the user can add and modify vehicles and vehicle details from this tab.
Construction in progress.

#### App info
All Autoshare relevant for the user can be accessed through this tab.
🚧 Construction in progress. 🚧






# Issues
**App:** [#3](https://github.com/mario11596/autoshare_application/issues/3) [#5](https://github.com/mario11596/autoshare_application/issues/5) [#8](https://github.com/mario11596/autoshare_application/issues/8) [#9](https://github.com/mario11596/autoshare_application/issues/9) [#14](https://github.com/mario11596/autoshare_application/issues/14) [#15](https://github.com/mario11596/autoshare_application/issues/15) [#16](https://github.com/mario11596/autoshare_application/issues/16) [#17](https://github.com/mario11596/autoshare_application/issues/17) [#32](https://github.com/mario11596/autoshare_application/issues/32)

# Assignees
-   Darijan Jelušić
-   Sara Majetić
-   Lana Miličević
-   Mario Negovetić
-   Patrik Pokorni