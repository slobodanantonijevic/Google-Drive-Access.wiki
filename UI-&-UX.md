# Jetpack Compose
The entire UI & UX of the app is created with Jetpack Compose, using a modern declarative approach instead of the traditional imperative approach (XML Layouts).

# Composable screens
### Login
Composable declaring a simple Sign-in screen, that contains only a Drive logo, a label explaining the necessity to sign in, and the actual Sign-in button.
The Sign-in button accepts the onClick action from the Login parent that triggers GoogleSignInClient() with _signInIntent_ that will guide the user through the rest of the sign in and permissions process.

<img src="https://user-images.githubusercontent.com/19684206/197559927-5fd011b7-7fe1-402e-8843-eb61ad96271c.jpg" width="160" height="360"> <img src="https://user-images.githubusercontent.com/19684206/197559974-a5f55062-94fd-4305-b398-79c961eb9550.jpg" width="160" height="360">

## Signed-in screens
### Drive
Drive composable creates the association of the NavController with a NavHost, and links it with the NavGraph. Thus serving as the actual hierarchy of the app's navigation behind user log-in. The NavGraph destinations are defined in the app's ui sub-package within _Destinations.kt_ file

### Folder and Files hierarchy
The hierarchy of browsing through folders is kept with the inner stack that is serving as the query towards Google Drive to fetch and display the correct list of files and folders
```kotlin
 val innerStack by rememberSaveable { mutableStateOf(Stack<String>()) }
```

### Browse & Shared
Composables that actually display files and folders in the user's Drive (MY DRIVE) or files shared with the user (SHARED WITH ME), by defining the correct starting point
```kotlin
 innerStack.push("'root' in parents") // My drive
```
```kotlin
 innerStack.push("sharedWithMe") // Shared with me
```

All of the three main screens of the app use the same declared Composable DriveList (described later in this document)
Tapping on a folder will dive deeper into the hierarchy, and display the content of the selected folder. Tapping on a file, however, will expand the list item and display the Preview button to the user, which on Click leads to the Preview screen (described later in the document). The navigation through the files and folders hierarchy should be easy and intuitive.

<img src="https://user-images.githubusercontent.com/19684206/197565410-13fbd09a-dc6a-4668-8bed-62426b4f0eea.jpg" width="160" height="360"> <img src="https://user-images.githubusercontent.com/19684206/197565444-07f59eae-a0e7-46c5-b96f-cb6f37b82fbe.jpg" width="160" height="360"> <img src="https://user-images.githubusercontent.com/19684206/197568270-071eb5bc-90e2-4c89-895f-4f768d5f837c.jpg" width="160" height="360"> <img src="https://user-images.githubusercontent.com/19684206/197568292-9fcbb719-c181-452f-b1cc-bc1f328089f5.jpg" width="160" height="360">

### Search
Search works equivalent to Browse and Shared screens, with two differences being a SearchTextField(), and it searches through both user's Drive, and shared files and folders. The search action is triggered by imeAction (ImeAction.Search), ie. tapping the search/return button on the software keyboard.

<img src="https://user-images.githubusercontent.com/19684206/197570051-f36eb226-d5d9-41da-b5eb-268722e00fa6.jpg" width="160" height="360"> <img src="https://user-images.githubusercontent.com/19684206/197570076-7bfc7a1a-31d3-4dd2-9eff-07d386a651e9.jpg" width="160" height="360">

### Preview
Composable WebView used to display the drive file preview, with a formed URL. The user can take further actions from the Drive's Web app to take some further actions on it.

<img src="https://user-images.githubusercontent.com/19684206/197573629-91cab704-99ec-419c-b031-d533fbb14dc5.jpg" width="160" height="360">

