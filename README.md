# RecipeRealm

Android recipe app written in Kotlin. It loads meals from TheMealDB web API and lets you browse by category, search for a meal, open its details and save favorites for offline use.

## Features
- Random meal of the day on the home screen
- Popular meals and meal categories
- Meals listed by category
- Search meals by name
- Meal details screen
- Favorites saved locally with Room

## Tech stack
- Kotlin, Android SDK
- MVVM (ViewModel, LiveData)
- Retrofit with Gson for the API calls
- Room for local storage
- Navigation Component with fragments
- Glide for images

## Project structure
```
app/src/main/java/com/elesely/reciperealm/
  activites/   screens (main, meal, category meals)
  fragments/   home, categories, search, favorites
  adapters/    RecyclerView adapters
  retrofit/    API interface and Retrofit instance
  db/          Room database, DAO, type converter
  viewmodel/   ViewModels
  pojo/        data models
```

## Run it
1. Clone the repository.
2. Open it in Android Studio and let Gradle sync.
3. Run the `app` configuration on an emulator or a device.

## Author
Mohamed Elesely, QA Engineer. [LinkedIn](https://www.linkedin.com/in/mohamed-elesely-42b24621b)
