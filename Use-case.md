<p align="center">
  <img  src="https://github.com/devrath/DroidKotlinCleanArchitecture/blob/main/images/usecase_banner.png">
</p>

### What is a use case in our project?
* Use case we refer to as a unit of work. In the project, every task we associate with a use case.
* In our implementation, we will execute every use case in a background thread and will post the result in the UI thread.
Background thread we can refer to as a co-routine.