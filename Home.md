#settings.gradle# 

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
      // add
      (  jcenter() )

    }


# build.gradle# 
implementation 'com.ebanx:swipe-button:0.4.0'


# src # 
https://www.youtube.com/watch?v=EaoUvLJczEg