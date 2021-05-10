## Navigation types

There are `2` types of navigation in android 
1. Navigating from `activity` to another `activity`
2. Navigating between the fragments 


***

* If we are following a `1`- `activity` and `multiple` `fragments` flows then there is no need for a `centralized navigation mechanism`.

`Ex`: Example on how to implement is available in the [developer docs](https://developer.android.com/guide/navigation/navigation-getting-started) and [my GitHub example](https://github.com/devrath/DroidAndroidJetpack)  


* If we are following the `multiple activities` approach then better to have a `navigator class` to encapsulate the `navigation invoking` part, we can inject this class in all the `activities` and use the instance to access the invoking method for the `activity`. 

_**Define the navigation class that can be injected**_

`@Singleton`
`class Navigator @Inject constructor(private val authenticator: Authenticator) {`

    `fun showMain(context: Context) {`
        `when (authenticator.userLoggedIn()) {`
            `true -> showMovies(context)`
            `false -> showLogin(context)`
        `}`
    `}`

    `private fun showLogin(context: Context) = context.startActivity(LoginActivity.callingIntent(context))`

    `private fun showMovies(context: Context) = context.startActivity(MoviesActivity.callingIntent(context))`

    `class Extras(val transitionSharedElement: View)`
`}`

and 

https://gist.github.com/devrath/9d73a74ace7fd7197d604867dbe05202



