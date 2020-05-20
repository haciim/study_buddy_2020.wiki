## Obtaining Source Code
You can clone the repository by executing the following command: `git clone https://github.com/haciim/study_buddy_2020.git`
## Directory Structure
Within our main project folder, there are there are the following files and directories:
* _gradle_ files: used for building the system
* _app_ directory: contains all major java files and java test files
* .md files: documentation for the system, (i.e. User Manual, README)
* _status_report_ directory: holds all of our previous weekly status reports
* _manual_resources_ directory: PNG's used in user manual
* _idea/libraries_ directory: Android Studio .xml files
* _.github_ directory: native build automation system
## Building the Software
Gradle is integrated to automatically build the system. To do so manually, you can click the green hammer on the top tool bar of Android Studio. Otherwise, run the _build_ task under the build directory in the gradle sidebar. 
## Testing the Software
Gradle will automatically test the system, otherwise, run the individual test cases in the `app/test/java` directory.
## Adding New Tests
_Naming Convention_: `class-being-testedTest.java`, individual method names describe more specific test case

_Test Harness_: JUnit
## Building a Release of the Software
* _build_ option bundle in Android Studio generates APK
* Open APK on Android
* _Sanity Check_: run program on phone or run simulation noted in [README](https://github.com/haciim/study_buddy_2020#study-buddy) 
* _Issues_: Please report any bugs under [Issues](https://github.com/haciim/study_buddy_2020/issues) of the repository