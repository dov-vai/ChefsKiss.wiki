<p align="center">
<img src="https://github.com/dov-vai/ChefsKiss/blob/dev/app/src/main/res/mipmap-xxxhdpi/ic_launcher_round.webp"/>
</p>

# Chef's Kiss

Chef's Kiss is a recipe keeper application for Android written using [Jetpack Compose](https://developer.android.com/jetpack/compose).

## Features

- Store, edit, remove recipes in the app
- Search, filter and order recipes 
- Shopping list from stored recipes
- Weekly meal planner
- Print/Export recipes as PDF files
- Setting timers
- Recipe tagging, rating and adding to favorites
- Unit conversion from metric to imperial and vice versa for ingredients
- Appealing Material Design with dynamic theming.

## Screenshots

<img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/06a41e3f-7f47-4117-9313-b6b045d46c16" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/04ce9ba5-8cdc-4d1e-bd86-48875603f5d3" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/adeba3cd-1ab9-41cd-b541-cab5f0589256" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/75a5aebf-57b7-438b-91ae-acc389c2778b" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/149f9404-745a-4b5c-825e-37e43eb364c6" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/68a91e49-46c1-4515-9c25-c2ca8a112241" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/ea571ba8-40b4-4e02-a801-cdef4129ebb3" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/84158821-ace9-4231-b8e5-ec6073b0a5ad" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/23e6f179-c6bb-4089-aae5-dc8cf1fd8259" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/30d1bea2-e90a-486d-994a-06f7d2b0809c" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/a77cb2b8-431d-4438-bed2-ba728c8cf03d" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/2d821a66-59f9-498e-834d-a1de992079ee" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/07dccf3a-8211-4ca4-a55d-94c10cfee20c" width="18%"></img> <img src="https://github.com/dov-vai/ChefsKiss/assets/160327869/455c509f-6347-40dc-8406-2cfc78051157" width="18%"></img> 

# Building

Prerequisites:
- Android Studio (optional)
- Android SDK 34

The easiest way is to to load the project using Android Studio and build from there.

However, it can also be done using the command line, in the project root directory run:

```sh
./gradlew app::assembleRelease
```
or for debug mode:
```sh
./gradlew app::assembleDebug
```

After that find the built APK file in `app/build/outputs/apk/release/app-release.apk`












