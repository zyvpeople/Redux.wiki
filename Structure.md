## Library components

* State
* Action
* Reducer
* Middleware
* Store
* Model
* Presenter

## State

State in library is defined as generic so it can be represented by every structure that you need - from primitive type (like Integer, String etc) to complex object. 

State should be **immutable**. 

You can use Kotlin's [data classes](https://kotlinlang.org/docs/reference/data-classes.html) that support immutability out of box.

For example:

```kotlin
data class ContactsState(val contacts: List<String>,
                         val loading: Boolean,
			 val error: Throwable?)
```

## Action

To define action there is special marker interface that must be implemented - Action.

Interface signature:

```kotlin
interface Action
```

Example of usage:

```kotlin
class LoadContactsAction : Action
class SaveContactsAction(val contacts: List<String>) : Action
class HandleErrorAction(val error: Throwable) : Action
```

Also it is suitable to have actions related to one functionality in one file - here you can use [sealed classes](https://kotlinlang.org/docs/reference/sealed-classes.html).

Example of usage:

```kotlin
sealed class ContactsAction : Action {
	class Load : ContactsAction()
	class Save(val contacts: List<String>) : ContactsAction()
	class HandleError(val error: Throwable) : ContactsAction()
}
```

There is predefined special action for error cases - ErrorAction. You will need it in future for model implementation.

Interface signature:

```kotlin
interface ErrorAction : Action {
    val error: Throwable
}
```

Example of usage:

```kotlin
class HandleErrorAction(override val error: Throwable) : ErrorAction
```

## Reducer

To define reducer there is special marker interface that must be implemented - Reducer<State>. It is parameterized with state.

Interface signature:

```kotlin
interface Reducer<State> {
    @NotNull
    State reduce(@NotNull State oldState, @NotNull Action action);
}
```

Example of usage:

```kotlin
class LoadContactsReducer : Reducer<ContactsState> {
    override fun reduce(oldState: ContactsState, action: Action): ContactsState =
        if (action is LoadContactsAction) {
            oldState.copy(loading = true)
        } else {
            oldState
        }
}
```

To reduce boilerplate code of checking action type there is special class - ActionReducer<State, Action>. It is parameterized with state and concrete action. It does type checking for you.

Example of usage:

```kotlin
class LoadContactsReducer : ActionReducer<ContactsState, LoadContactsAction>(LoadContactsAction::class.java) {
    override fun reduceAction(oldState: ContactsState, action: LoadContactsAction): ContactsState =
        oldState.copy(loading = true)
}
```

TODO