# Introduction
The final tab in the navigation bar. Through the user tab, users can access all details concerning their profile, as well as app-related info. This tab contains three buttons that lead to user's personal information, card information, and personal vehicles. The main features of these screens are editing user's personal information and editing, adding, or deleting their cards and vehicles. On the information screen, the user can also check their average rating scores.


## Information
The information screen provides the user an overview of their profile and personal information such as name, age, email, and license ID. It also lets the user see their average scores as renter/retee. Through this screen, the user can also edit all their profile info, excluding ratings.

## Cards
### List of cards
The ```UserCardInfoActivity``` displays all user`s cards that are saved in shared preferences. By storing locally sensitive informations, such as, card number and CVV, we protect the user.
The main functionality we have enabled here is that the user can delete the card by moving the card to the left with his finger after which he gets a pop up screen to confirm the deletion.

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
The user can add a new card by entering card number, due, cvv, holder name and surname, address, city, postal code and country. If all data is entered, a new object will be created as ```newCardUser``` and it will be saved in shared preferences. The functionality we have enabled here is that while the user enters data, three listeners are used at the same time. When entering the card number, the char '-' will be appear after every four numbers. Also, when entering a due date, the char '\' will be placed between the number of months and the year, while with cvv input, it is checked whether the user has entered exactly four numbers.

```kotlin
private fun applyCardFormatting() {
   card_number.addTextChangedListener(CardNumberFormatX())
   card_due.addTextChangedListener(DueDateFormat())
   card_cvv.addTextChangedListener(CvvFormat())
}
```

### Problems
Our biggest problem with card was allowing to delete the card. At first we wanted a delete sign next to each card and to automatically delete the default card, but we couldn not enable it. For some unknown reason, android could not recognize which object should delete. After researching, we came to the conclusion that it is the best to allow users to delete on left swipe for each card.

## Vehicles
The user can view, add and edit their personal vehicles and vehicle details from this tab. Construction in progress.

## App info
All Autoshare relevant for the user can be accessed through this tab. Construction in progress.

# Issues

[#8](https://github.com/mario11596/autoshare_application/issues/8) [#9](https://github.com/mario11596/autoshare_application/issues/9) [#12](https://github.com/mario11596/autoshare_application/issues/12) [#19](https://github.com/mario11596/autoshare_application/issues/19) [#23](https://github.com/mario11596/autoshare_application/issues/23) [#32](https://github.com/mario11596/autoshare_application/issues/32)


# Assignees
* Sara Majetić
* Lana Miličević
* Mario Negovetić

