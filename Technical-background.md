# Technical background
The technology used revolves around 
* [Kotlin](https://kotlinlang.org/)
* [Hilt DI](https://dagger.dev/hilt/)
* [Retrofit](https://square.github.io/retrofit/) & [OkHttp](https://square.github.io/okhttp/)
* MVVM
* [Jetpack Compose](https://developer.android.com/jetpack/compose)

The architecture is done purely with Jetpack Compose omitting Fragments entirely. It is simplified to give relative ease to any possible future upgrades of the solution. MVVM approach is implemented combined with Hilt dependency injection, and Retrofit with OkHttp serving as a client for [Drive REST API](https://developers.google.com/drive/api/v3/reference/about)

### MainActivity
Acts as a main container for the UI. It prepares the launcher for the Google Sign-in client and defines the path for the UI depending on whether the user is signed in. 

```kotlin     
    /**
     * The actual main compose content container
     */
    @Composable
    fun ComposeMe(token: String?) {
        when (token) {
            null -> Login {
                viewModel.setLoading(true)
                requestLogin()
            }
            else -> {
                viewModel.setLoading(false)
                Drive(viewModel)
            }
        }
    }
```

### DriveViewModel
Serves the purpose of the app's main and only ViewModel, whose main purpose is to preserve and manipulate states used by Composable elements within the app. It also serves as the gateway towards [Drive REST API](https://developers.google.com/drive/api/v3/reference/about) implementation.
```kotlin 
    /**
     * Hoisted states for Jetpack Compose to monitor:
     * files (list), (auth) token, (response) error, loading (dialog), displayTabRow, preview (URL)
     */

    private val _files = mutableStateListOf<DriveFile>()
    val files: List<DriveFile>
        get() = _files

    private var _token by mutableStateOf<String?>(null)
    val token: String?
        get() = _token

    private var _error by mutableStateOf<String?>(null)
    val error: String?
        get() = _error

    private var _loading by mutableStateOf(false)
    val loading: Boolean
        get() = _loading

    private var _displayTabRow by mutableStateOf(true)
    val displayTabRow: Boolean
        get() = _displayTabRow

    private var _preview by mutableStateOf<String>("")
    val preview: String
        get() = _preview
```
```kotlin
    /**
     * Get the list of files from Drive API, per set query
     */
    fun fetchFiles(query: String) {
        clearFiles()
        setLoading(true)
        viewModelScope.launch(Dispatchers.IO) {
            when (val response = repo?.getFiles(_token, query)) {
                is NetworkResponse.Error -> {
                    handleError(response)
                }
                is NetworkResponse.Success -> {
                    setFiles(response.body)
                    resetError()
                }
            }

            return@launch
        }
    }
```

### DriveRepository
Main and only repository of the app serving as a single source of truth
```kotlin
    /**
     * Check if the user is already logged in
     */
    fun checkLoggedIn(context: Context): GoogleSignInAccount? {
        return GoogleSignIn.getLastSignedInAccount(context)
    }

    /**
     * @GET method aiming at file.list endpoint of the Drive REST API v3
     */
    suspend fun getFiles(token: String?,
                         query: String = ""): NetworkResponse<FilesResponse, ErrorResponse> {
        return api.getFiles("Bearer $token", query)
    }
```

### Jetpack Compose
Jetpack Compose is a modern toolkit for building native Android UI. Jetpack Compose simplifies and accelerates UI development on Android with less code, powerful tools, and intuitive Kotlin APIse.

For details about Composable screens visit the separate document **[HERE](https://github.com/smallpdf-recruiting/mobile-android-slobodan-antonijevic/wiki/UI-&-UX)**

## Composable components
Components are created to give the architecture robustness and re-usability with ease.
* **DriveList** used by Browse, Shared and Search screens to display files and folders and handle the hierarchy of browsing.
* **FileItem** an item blueprint for DriveList's LazyList displaying file or folder
* **BackItem** an item blueprint for DriveList's LazyList to display back navigation in files and folders browsing hierarchy
* **PrimaryButton** main app's button blueprint
* **SearchTextField** blueprint for app's search input
* **TabRow** composable declaring the navigation tabs
