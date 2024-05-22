# Application

Chef's Kiss uses the recommended Jetpack Compose architecture. Read more [here](https://developer.android.com/develop/ui/compose/architecture).

All of the composables defined in the UI source directory use the MVVM (Model-View-ViewModel) architecture as seen below. 

![Application Architecture](https://github.com/dov-vai/ChefsKiss/assets/160327869/f5c19055-8e93-4fd0-a7b6-8dd3592b2b47)

Models are further abstracted using the Repository Pattern.

Manual dependency injection is used to initialize the ViewModel class objects.

## Technologies used
- [Jetpack Compose](https://developer.android.com/develop/ui/compose) (Framework)
- [Room](https://developer.android.com/training/data-storage/room) (Database)
- [Coil](https://coil-kt.github.io/coil/) (Image loading)

# Database

![Database Architecture](https://github.com/dov-vai/ChefsKiss/assets/160327869/acac4d1d-eb96-4c03-9b48-c7991f75b558)

A restriction that is not enforced programmatically is that the date in the planner_recipes table must be written as a string in the format of yyyy-mm-dd.

That is also mentioned in the code as a reminder.

# Project structure

```
.
└── chefskiss
    ├── ChefsKissApplication.kt               - entry point of the app
    ├── data                                  - models and utilities directory
    │   ├── AppContainer.kt                   - contains the classes to be injected into view models
    │   ├── config
    │   ├── datasources
    │   ├── enums
    │   ├── ingredient
    │   ├── pdf
    │   ├── recipe
    │   ├── RecipeDatabase.kt
    │   ├── tag
    │   └── utils
    └── ui                                    - composables directory (split into directories of screen + view model)
        ├── app
        ├── AppViewModelProvider.kt           - view model factory that initializes the required view models
        ├── components                        - reuseable composables directory
        │   ├── filter
        │   ├── picker
        │   ├── search
        │   └── viewmodel
        │       └── BaseViewModel.kt          - abstract view model that is reused for snackbar messages
        ├── homescreen
        ├── mealplanner
        ├── navigation
        ├── recipescreen
        ├── selectionscreen
        ├── shoppinglist
        ├── theme
        └── timer
```