# Project report

## Preliminary Analysis
I started the project reading the requirements and briefly analyzing the documentation and the main features of (i) the external libraries required for the project (`react-navigation` and `mobX`, in particular), and (ii) the `TMDB` API.

## Application Design
I generated a quick design of the application with a graphic design software, `Affinity Designer`.

## Development Process
I initialized the project and I started to incrementally generate screens and add functionalities.

Firstly, I implemented the main stack navigators, composed of: 

- A `Home` screen that shows a carousel of the popular movies, other than three different collections of movies (the current playing movies, the upcoming movies, and the top rated movies)
- A `Movie` screen that shows the details of a selected movie (the poster, an overview, the realease date, the trailer) and a collection of similar movies.
- A `Genres` screen that displays the list of all the genres in the TMDB database.
- A `Genre` screen that displays a collection of movies for the selected genre.

To roughly test the behavior of the screens and populate them with data, I mocked the data with the results of real API calls perfomed to the TMDB servers, with `Postman`.

Then I created the tab navigator of the application and I implemented the api calls to the TMDB servers to fetch real data.

`Note`: in a real application the api calls probably should not be directly performed by the front-end application. The front-end application should communicate only with the corresponding back-end of the application (in order to guarantee the security of the information exchanged with other servers).

`Note`: the implemented API infrastructure is able to continuosly fetch new data when the user reach the end of a movie collection.

`Note`: the error catch system is weak to save time.

After that, I implemented the state mangement infrastructure with mobX, storing the results of the API calls and improving the performance of the application.

Then I developed the authentication system with `AsyncStorage`.

`Note`: a real authentication system should generate a communication between the front-end of the application and the back-end (installed on some servers in the world). In my case, I faked the communication with the server performing a guest session request to the TMDB api, to generate tokens and simulate a real session. I used the community library `AsyncStorage` to emulate a database, register users, and save the session of the current user within the application.

The authentication system is composed of a stack navigator with 3 screen:

- A `Splash` screen that is shown when the application starts. Behind the scenes, the splash screens checks the presence of a valid session, and switches between the authentication screen or the home screen of the application.
- A `Login` screen that lets the user to insert the credentials and logs in to the application.
- A `SignUp` screen to register a new user.

`Note`: the input validation system is weak to save time.


Finally, I performed some layout improvement and I added the possibility to see trailer of a movie within the application.

`Note`: The `YoutubePlayer` component (from an external library) used to play youtube videos within the application contains a well known [bug](https://github.com/LonelyCpp/react-native-youtube-iframe/issues/110). It generates some instabilities if the opacity of the corresponding `WebView` is not set to 0.99. The problem should be fixed, but if you notice some instabilities, please remove the custom `MovieTrailer` component from the `MovieScreen`: it will remove the trailer functionality, improving the application stability.

## Self-critical analysis

### Time
- Expected weeks to complete the work: 2 weeks

- Actual weeks to complete the work: 3 weeks
  
- Expected time to complete the work: 10 hours
  
- Actual time to complete the work: 25 hours

### Programming Language
Given the limited time available to develop the project and the limited knowledge of `Typescript`, I preferred to use `JavaScript` to "improve" the development speed at the cost of security. I know I should prefer a compiled programming language, but quickly analyzing the main goals of the project I think this could have a minor impact on your final evaluation.

### Testing
The development process should involves an incremental generation of test cases to verify the quality and ensure the correctness of the application. Honestly, I did not have time to setup `detox`, learn the syntax and generate test cases. But if this can have a great impact on your final evaluation I can create some test cases in the next days.

### Responsiveness
I checked the correctness of the layout only on two `Android` emulators (Pixel 4 API 29, and Nexus 5 API 29). I cannot guarantee the perfect responsiveness on all the screens.
Moreover, I am currently a Windows user therefore I did not have the possibility to verify the correctness of the layout and the functionalities on `iOS` emulators.