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

### Problems

We've had issues while trying to implement card deletion. At first, we tried to have a delete button but we culdn't get it to work. There was a wierd issue with unknown cause making Android to sometimes delete the wrong object. 

After researching, we came to the conclusion that it is the best to allow users to delete on left swipe for each card.

## Vehicles

The user can view, add and manage their personal vehicles and vehicle details from this tab. 🚧 Construction in progress. 🚧

## App info

All relevant app info for the user can be accessed through this tab. 🚧 Construction in progress. 🚧

# Issues

**App:** [#8](https://github.com/mario11596/autoshare_application/issues/8) [#9](https://github.com/mario11596/autoshare_application/issues/9) [#12](https://github.com/mario11596/autoshare_application/issues/12) [#19](https://github.com/mario11596/autoshare_application/issues/19) [#23](https://github.com/mario11596/autoshare_application/issues/23) [#32](https://github.com/mario11596/autoshare_application/issues/32)

**Api:** [#1](https://github.com/ppokorni/autoshare_api/issues/1) [#8](https://github.com/ppokorni/autoshare_api/issues/8)

# Assignees
* Sara Majetić
* Lana Miličević
* Mario Negovetić

