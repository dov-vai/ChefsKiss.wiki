# Application

Chef's Kiss uses the recommended Jetpack Compose architecture. 

All of the composables defined in the UI source directory use the MVVM (Model-View-ViewModel) architecture as seen below. 

![Application Architecture](https://github.com/dov-vai/ChefsKiss/assets/160327869/f5c19055-8e93-4fd0-a7b6-8dd3592b2b47)

Models are further abstracted using the Repository Pattern.

Manual dependency injection is used to initialize the ViewModel class objects.

## Technologies used
- [Jetpack Compose](https://developer.android.com/develop/ui/compose) (Framework)
- [Room](https://developer.android.com/training/data-storage/room) (Database)
- [Coil](https://coil-kt.github.io/coil/) (Image loading)

# Database

![Database Architecture](https://github.com/dov-vai/ChefsKiss/assets/160327869/85b4bb22-70d5-46c1-8fe0-8e76be889a9d)




