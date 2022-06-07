# Introduction
This tab contains three buttons that lead to all information about weather forecast, fuel prices and traffic info.

## Weather forecast
The user enters the name of the city from which he wants to be shown today's weather forecast and for 7 today weather forecast. After retrieving data using the request API [Open Weather](https://openweathermap.org/api/one-call-api) on `WeatherFragment` displays the detailed information which include wind, pressure, date, max temperature, min temperature, humidity, current air temperature, data update time and the place for which it is displayed.

Two separate API calls are used to store data separately within the object. When calling the functions `makeApiRequest` and `makeAPIRequestWeek`, 4 main variables are sent, which are latitude, longitude, API key and units for temperature. 

```kotlin
 private fun makeAPIRequestWeek() {
        val BASE_URL = "https://api.openweathermap.org/data/2.5/"
        val apiKey = getString(R.string.WEATHER_API_KEY)

        val api: APIRequest = Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .addCallAdapterFactory(RxJava2CallAdapterFactory.create())
            .build()
            .create(APIRequest::class.java)


        GlobalScope.launch(Dispatchers.IO) {
            val call: Call<WeatherForecastItem> =
                api.getCurrentWeatherWeek(latitude, longitude, apiKey, units)

            val response: Response<WeatherForecastItem> = call.execute()
            val allForecast: WeatherForecastItem? = response.body()

            try {
                if (allForecast != null) {
                    for (item in allForecast.daily) {
                        forecastList.add(item)
                    }

                    withContext(Dispatchers.Main) {
                        setUpRecyclerView()
                    }
                }
            } catch (e: Exception) {
                println(e.toString())
            }
        }
    }
```

The display of seven-day data is enabled by `RecyclerView` which dynamically displays data using a predefined layout.

```kotlin
override fun onBindViewHolder(holder: ViewHolder, position: Int) {

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            holder.date.text= java.time.format.DateTimeFormatter.ofPattern("MMM d")
                .withLocale(Locale.UK)
                .withZone(ZoneId.of("UTC"))
                .format(java.time.Instant.ofEpochSecond(forecast[position].dt))
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            holder.day.text = java.time.format.DateTimeFormatter.ofPattern("EEE")
                .withLocale(Locale.UK)
                .withZone(ZoneId.of("UTC"))
                .format(java.time.Instant.ofEpochSecond(forecast[position].dt))
        }

        holder.max.text = forecast[position].temp.max.roundToInt().toString() + "°C"
        holder.min.text = forecast[position].temp.min.roundToInt().toString() + "°C"

        val icon: String = forecast[position].weather.get(0).icon
        val iconUrl = "http://openweathermap.org/img/w/$icon.png"
        Glide.with(context)
            .load(iconUrl)
            .into(holder.icon)

    }
```
### Problems
The biggest problem in this task was getting the data in the right way. Since the API requires that the data be stored correctly in the correct data type, all variables had to be carefully monitored. We solved this problem by taking an example of json text, and generated all the necessary classes from it.


## Fuel prices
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

## Roads and traffic info
This screen will contain current traffic information for Croatia. 🚧 It's construction is in progress. 🚧

---

# Issues

**App:** [#14](https://github.com/mario11596/autoshare_application/issues/14) [#16](https://github.com/mario11596/autoshare_application/issues/16) [#15](https://github.com/mario11596/autoshare_application/issues/15) 

# Assignees
* Darijan Jelušić
* Lana Miličević
* Mario Negovetić
* Sara Majetić

--- 

# Credits
* [Storyset Illustrations](https://storyset.com/) for weather illustration
* [Material Icons](https://mui.com/material-ui/material-icons/)
* Pressure Sensor by Randolph Novino from [NounProject.com](NounProject.com)
* Gas station logos have been taken from their respective web pages.