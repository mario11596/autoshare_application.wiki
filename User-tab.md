# Introduction
The final tab in the navigation bar. Through the user tab, users can access all details concerning their profile, as well as app-related info. This tab contains three buttons that lead to user's personal information, card information (for payment), and personal vehicles. The main features of these screens are editing user's personal information and editing, adding, or deleting their cards and vehicles. On the information screen, the user can also check their average rating scores.


## Information
The information screen provides the user an overview of their profile and personal information such as name, age, email, and license ID. It also lets the user see their average scores as renter/retee. Through this screen, the user can also edit all their profile info, excluding ratings.

## Cards
### List of cards
The ```UserCardInfoActivity``` displays all of the user`s cards that are saved in _shared preferences_. We've chosen to store them localy only to ensure the user's sensitive information protection.

In addition to viewing, the stand-out functionality we have enabled here is the user's ability to delete the card by swiping the card to the left after which he gets a pop up to confirm the deletion.

```kotlin
private var itemTouchHelperCallback: ItemTouchHelper.SimpleCallback = object : ItemTouchHelper.SimpleCallback(0, ItemTouchHelper.LEFT) {
    override fun onMove(recyclerView: RecyclerView, viewHolder: RecyclerView.ViewHolder, target: RecyclerView.ViewHolder): Boolean {
       return false
    }

    override fun onSwiped(viewHolder: RecyclerView.ViewHolder, direction: Int) {
       callDialog(viewHolder.layoutPosition)
    }
}
```
To create a list of cards, we used a ```CardListAdapter```. Recycler View fills in each card separately with its data, and if the user deletes one of his card, the screen will refresh and the user will see the new current status.

### Add new card

The user can add a new card by entering the card number, date, CVV, holder name and surname, address, city, postal code and country. If all of the data is entered, a new object will be created as ```newCardUser``` and it will be saved in shared preferences. 

The functionality we have enabled here is that while the user enters data, three listeners serving as input field masks are used. When entering the card number, the separator '-' will be appear after every four numbers. Also, when entering a due date, the char '\' will be placed between the number of months and the year, while with CVV input, it is checked whether the user has entered exactly three or four numbers.

```kotlin
private fun applyCardFormatting() {
   card_number.addTextChangedListener(CardNumberFormatX())
   card_due.addTextChangedListener(DueDateFormat())
   card_cvv.addTextChangedListener(CvvFormat())
}
```


## Vehicles
🚧 Construction in progress. 🚧

The user can view, add and manage their personal vehicles and vehicle details from this tab. 
When this tab is accessed, a list of the user's vehicles is shown, and a button at the bottom of the screen can be used to add a new one.

### Adding a new vehicle
A new vehicle can be added through 2 phases: basic details and extra info. The basic details include all non-nullable vehicle parameters (brand, model, seats and doors count, manufacture year, license plate, registration expiry date, image) and an optional description. In the second phase, the user can add extra vehicle details, metrics and available features.

#### Basic vehicle information
The flow of adding a new wehicle spreads across 3 screens, realised as fragments of `VehicleAddActivity` and connected through `VehicleInfoViewModel`. In the first one (`BrandFragment`), the user selects their vehicle's manufacturer from a list of manufacturers gotten from [NHTSA Vehicle API](https://vpic.nhtsa.dot.gov/api/). This screen was constructed in such a way to ensure manufacturer name consistency throughtout the Autoshare community (and database). The list is interactive and updated on every key change, prompting up to 10 suggestions that match with the current state of the user's input.

The next screen (`ModelFragment`) does the same, but for model. Depending on manufacturer (brand) selection in the previous screen, a call is made to the same API to fetch all models of that manufacturer.
```kotlin
    /**
     * Method for making model name suggestions in recyclerview.
     * Max length is 10 as to better the user experience.
     *
     * @param substring: value of model name in edit text
     */
    @SuppressLint("NotifyDataSetChanged")
    private fun handleDisplayedModels(substring: String) {
        val tmpModelsList = mutableListOf<ModelInfo>()

        modelsList.forEach { model ->
            if (model.Model_Name.replace("\\s".toRegex(), "")
                    .startsWith(substring.replace("\\s".toRegex(), ""))
            ) {
                tmpModelsList.add(model)
            }

            if (tmpModelsList.size >= 10) {
                adapter.setItems(tmpModelsList)
                adapter.notifyDataSetChanged()
                return
            }
        }

        adapter.setItems(tmpModelsList)
        adapter.notifyDataSetChanged()
    }
```

The third screen (`DetailsFragment`) lets the user input all the remaning previously mentioned values, keeping the finish button disabled while non-nullable values are null or empty. A feature worth mentioning here is the image - it is loaded as a Bitmap and converted to a base64 String to be stored on the backend. All of this, and the necessary UI changes associated with image loading, is done through a custom image handler.

```kotlin
    /**
     * Load image URI, apply default resolution and perform necessary UI changes.
     */
    private var selectedImageHandler =
        registerForActivityResult(StartActivityForResult()) { result: ActivityResult ->
            if (result.resultCode == Activity.RESULT_OK) {
                val data = result.data
                if (data != null && data.data != null) {
                    val selectedImageUri: Uri? = data.data

                    try {
                        val selectedImageBitmap = MediaStore.Images.Media.getBitmap(
                            requireActivity().contentResolver,
                            selectedImageUri
                        )

                        val maxSize = 720
                        val outWidth: Int
                        val outHeight: Int
                        if (selectedImageBitmap.width > selectedImageBitmap.height) {
                            outWidth = maxSize
                            outHeight =
                                selectedImageBitmap.height * maxSize / selectedImageBitmap.width
                        } else {
                            outHeight = maxSize
                            outWidth =
                                selectedImageBitmap.width * maxSize / selectedImageBitmap.height
                        }

                        val resizedBitmap =
                            Bitmap.createScaledBitmap(
                                selectedImageBitmap,
                                outWidth,
                                outHeight,
                                false
                            )

                        selectedImageBase64 = encodeBitmapToBase64(resizedBitmap)

                        iv_added_image.setImageBitmap(selectedImageBitmap)
                        iv_added_image.visibility = VISIBLE
                        iv_add_image.visibility = INVISIBLE
                        tv_add_image.visibility = INVISIBLE

                        btn_add_image.setBackgroundColor(
                            ContextCompat.getColor(
                                requireContext(),
                                R.color.light_grey
                            )
                        )
                        btn_add_image.text = getString(R.string.change)

                        checkRequiredInputs()
                    } catch (e: IOException) {
                        e.printStackTrace()
                    }
                }
            }
        }
```

Finally, when information has been entered, on the click of the "Save vehicle" button, all entered vehicle info is sent to to the server through a POST request.
```kotlin
    @FormUrlEncoded
    @POST("vehicles/create")
    suspend fun createVehicle(
        @Field("owner_id") ownerID: Int,
        @Field("brand") brand: String,
        @Field("model") model: String,
        @Field("year") year: Int,
        @Field("seat_count") seats: Int,
        @Field("door_count") doors: Int,
        @Field("licence_plate") licensePlate: String,
        @Field("registered_until") registeredUntil: Date,
        @Field("image") image: String,
        @Field("description") description: String,
        @Field("rent_cost") rentCost: Float,
        @Field("daily_distance_limit") dailyDistanceLimit: Float,
        @Field("cost_per_kilometer") costPerKilometer: Float,
        @Field("rating_avg") ratingAvg: Float
    ): Vehicle
```

The user is taken to a new screen with a message about vehicle adding success, where from they can navigate back to Autoshare or continue adding extra vehicle information.


#### Extra vehicle information
🚧 Construction in progress. 🚧


### Problems

* We've had issues while trying to implement card deletion. At first, we tried to have a delete button but we couldn't get it to work. There was a weird issue with unknown cause making Android to sometimes delete the wrong object. After researching, we came to the conclusion that it is the best to allow users to delete on left swipe for each card.

* The NHTSA Vehicle API brands response was too large to handle, and would slow the application down. Considering that the list is unlikely to change much in practice, we saved that list locally to `res/raw/brands.json`, where it is read every time the brand fragment is created. The list is sorted alphabetically as to optimise performance a bit, considering the search for brands finishes on 10 matches found. As future work, we would like to optimise search performance even further and implement searching through multiple words - e.g., searching for "Rover" would list "Land Rover" as a match.


## App info

All relevant app info for the user can be accessed through this tab. 🚧 Construction in progress. 🚧

---

# Issues

**App:** [#5](https://github.com/mario11596/autoshare_application/issues/5) [#8](https://github.com/mario11596/autoshare_application/issues/8) [#9](https://github.com/mario11596/autoshare_application/issues/9) [#12](https://github.com/mario11596/autoshare_application/issues/12) [#17](https://github.com/mario11596/autoshare_application/issues/17) [#19](https://github.com/mario11596/autoshare_application/issues/19) [#23](https://github.com/mario11596/autoshare_application/issues/23) [#32](https://github.com/mario11596/autoshare_application/issues/32)

**Api:** [#1](https://github.com/ppokorni/autoshare_api/issues/1) [#8](https://github.com/ppokorni/autoshare_api/issues/8)

# Assignees
* Sara Majetić
* Lana Miličević
* Mario Negovetić

---

# Credits
* [Storyset Illustrations](https://storyset.com/)
* [icons8 ](https://icons8.com/) for car extras icons