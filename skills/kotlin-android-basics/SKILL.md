---
name: kotlin-android-basics
description: Build native Android apps in Kotlin with Jetpack Compose, ViewModels, and coroutines.
---

# Kotlin Android Basics

## When to use

- Starting a native Android app in Kotlin.
- Building UI with Jetpack Compose and Material 3.
- Managing state with ViewModels, StateFlow, and coroutines.
- Fetching APIs with Retrofit and persisting data with Room.
- Preparing a signed release build for the Play Store.

## Workflow

1. Create the project in Android Studio with the Compose template; confirm it builds and runs on an emulator or device.
2. Structure by feature with clear layers: UI (Compose), ViewModel, repository, and data sources (network/database).
3. Build screens as composable functions taking state and event lambdas; keep them stateless and previewable with `@Preview`.
4. Hold screen state in a `ViewModel` exposing `StateFlow<UiState>`; collect it in Compose with `collectAsStateWithLifecycle`.
5. Do async work in coroutines scoped to the ViewModel (`viewModelScope`); never block the main thread with network or disk I/O.
6. Fetch APIs with Retrofit + kotlinx.serialization or Moshi; model responses as data classes and map them to domain models.
7. Persist structured data with Room; store small preferences with DataStore; keep tokens in encrypted storage.
8. Navigate with Navigation Compose and typed routes; handle deep links and back-stack behaviour deliberately.
9. Request runtime permissions at point of use, explain why, and provide a fallback when denied.
10. Write unit tests for ViewModels/repositories and Compose UI tests for critical flows; build a signed AAB for release.

```kotlin
data class TodoUiState(
    val isLoading: Boolean = false,
    val todos: List<Todo> = emptyList(),
    val error: String? = null,
)

class TodoViewModel(
    private val repository: TodoRepository,
) : ViewModel() {
    private val _state = MutableStateFlow(TodoUiState(isLoading = true))
    val state: StateFlow<TodoUiState> = _state.asStateFlow()

    init { load() }

    fun load() {
        viewModelScope.launch {
            _state.value = TodoUiState(isLoading = true)
            try {
                _state.value = TodoUiState(todos = repository.fetchTodos())
            } catch (e: IOException) {
                _state.value = TodoUiState(error = "Network error. Try again.")
            }
        }
    }
}
```

## Quality checks

- [ ] UI state survives rotation and process recreation where expected.
- [ ] No network or disk work on the main thread.
- [ ] Loading, error, and empty states are designed, not blank screens.
- [ ] Permissions requested in context with denial handled.
- [ ] Release AAB is signed, minified, and tested on a real device.
- [ ] No private API keys hardcoded in source or resources.

## Pitfalls

- Putting business logic and network calls directly in composables.
- Leaking coroutines or contexts by holding Activity references in ViewModels.
- Mutable state scattered across composables instead of a single UiState.
- Ignoring configuration changes, losing form input on rotation.
- Hardcoding strings instead of `strings.xml`, blocking localisation.
- Shipping with debug signing or `debuggable=true` in release.
