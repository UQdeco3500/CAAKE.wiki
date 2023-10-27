_[Back To Documentation of Work](https://github.com/UQdeco3500/CAAKE/wiki/Documentation-of-Work)_

# Digital

## Building Decision

Based on the outcome produced in the high fidelity prototype, a code based prototype was generated to help visualise the our companion app, as well as evaluate the effectiveness of the app functionality interactions and how well they align with our project goals. The companion app consists of all of our MVP features, enough to portray the overall process of collecting images and sending it through to the Framilia (holo frame). The stylings were made exactly like our high fidelity prototype.

We choose to code with React Native because it is well-suited for rapid prototyping. It allows us to quickly create a functional prototype of the app, allowing users to visualise and test the design and functionality early in the development process. Additionally, React Native allows us to see immediate results as we make changes, which accelerates the development process. This feature is valuable for quickly iterating on the app's design and functionality as we have a very time limited schedule on this project. Lastly, React Native allows the creation of reusable UI components and libraries. Thus, simplifies our development and design, allowing us to build a consistent and aesthetically pleasing user interface.

## Production Stage

### Setting Up Dependencies

{ useRef, useState, useContext }: useRef is used to create mutable references to components and their properties. In our code, we use it to create a reference to the camera component (cameraRef). useState is used to declare and manage state variables within our components. such as whether the camera is open, if a picture has been taken, and many more. useContext is used used for managing shared data and application state.

{ SafeAreaView }: used to ensure that our app's content is displayed within safe areas of the device's screen.

{ Camera }: We use the 'expo-camera' library to provide access to the camera component and integrate camera functionality into our app prototype.

{ MediaLibrary } and { ImagePicker }: used to interact with the device's media library and select images from the device's gallery.

{Carousel} and {Pagination}: We are using a carousel to store the image taken or chosen and display the images in a scrollable container. The Pagination component is used to indicate the current position within the carousel.

### Initialising Functions

openCamera Function:
* This function is triggered when you want to open the device's camera.
* It sets the state variable isCameraOpen to true, indicating that the camera is now open.

closeCamera Function:
* This function is used to close the camera.
* It sets the state variable isCameraOpen to false, indicating that the camera is closed.

saveImage Function:
* This function is responsible for saving an image to the device's gallery.
* It checks if an image is available (stored in the image state variable).
* If an image is available, it uses the MediaLibrary to create and save the image as an asset in the gallery.
* It also displays an alert message, notifying the user that the picture has been saved.
* Finally, it sets the image state to null.

takePicture Function:
* This function is used for capturing a picture using the device's camera.
* It checks if the cameraRef (a reference to the camera component) is available.
* If the camera reference is available, it captures a picture using the takePictureAsync method.
* The captured image data is stored in the data variable.
* It adds the new image data to the imageList array, indicating that it is of type 'camera' and providing the URI.
* It sets the imageList state with the updated array.
* It also sets the isPictureTaken state to true, and displays an alert to indicate that the image has been added.

pickImage Function:
* This function allows users to select an image from the device's gallery.
* It uses the ImagePicker library's launchImageLibraryAsync method to open the gallery.
* If the user selects an image (not canceled), it adds the selected image data to the imageList array, indicating that it is of type 'gallery' and providing the URI.
* It sets the imageList state with the updated array.
* If the user cancels the selection such as showing a message or taking no action.

toggleFlash Function:
* This function is used to turn on and off the camera flash.
* It checks the current flash mode (flash) and toggles it between on and off.
* It sets the new flash mode using the setFlash function.
* It also displays an alert to inform the user of the flash mode change.

chunk Function:
* This function is used to split an array into smaller chunks of a specified size.
* It takes an array and the size of each chunk as parameters.
* It iterates through the input array and creates smaller arrays (chunks) of the specified size.
* It returns an array of these smaller chunks.

shareGrid Function:
* This function is used to share the gallery, indicating that images have been sent successfully.
* It checks if there are images in the imageList (length is greater than 0).
* If there are images, it displays an alert with the message 'Images sent successfully.'
* If there are no images, it displays an alert with the message 'Please add more than one image to share.'

### Rendering

Camera Interface:
* If isCameraOpen is true, it renders the camera interface using the <Camera> component.
* Buttons for toggling between the front and back camera (icon={'retweet'}), and for toggling the flash (icon={'flash'}).
* Inside the camera view, it checks if an image is available. If there is an image, it displays it along with buttons for retaking the picture and saving it. If there is no image, it displays a button for taking a picture.

Closing the Camera:
* At the bottom of the camera interface, there is a "CLOSE" button. When clicked, it triggers the closeCamera function to close the camera and return to the gallery view.

Gallery View:
* If isCameraOpen is false, it renders the gallery view using a <SafeAreaView>.
* It contains a header with a "Back" button, allowing the user to navigate back to the camera interface.
* The main content of the gallery view consists of a Carousel, which displays the images in a scrollable view.
* It uses the FlatList to display images in a grid format with 3 columns and 3 rows.
* The user can scroll through the images, and there is a pagination component to indicate the current position.
* At the bottom of the gallery view, there is a "Share Gallery" button. Clicking this button triggers the shareGrid function to share the gallery, with a corresponding alert message.
* Below the "Share Gallery" button, there is a view that can be opened by clicking the "plus-square" icon. The view contains options for selecting images from the gallery or opening the camera interface.

### Implementing Navigation

Firstly, Importing Navigation Dependencies such as @react-navigation library and include components like createStackNavigator, NavigationContainer, and other relevant elements. We divided the app into 3 main screens which are ProfileScreen, HomeScreen, and PhoneCamera. Each screen represents a unique page or view in our app. 

Moreover, we are using the createStackNavigator function to create stacks for the screens. Each stack represents a set of screens that can be navigated within a specific flow. The top NavigationContainer component is wrapped around the app. This container holds the navigation state and provides the context for navigation throughout the app. 

Finally, to navigate from one screen to another, we are using navigation actions. For example, navigation.navigate('ScreenName') action within a screen's component to move to another screen.

### Styling
<img width="300" src="https://github.com/UQdeco3500/CAAKE/assets/110016922/ab7e99b2-c791-4c58-89ce-9b55b7db21ec">
<img width="300" src="https://github.com/UQdeco3500/CAAKE/assets/110016922/85a8a06f-eba4-46a6-abf8-4f2902cd9c45">

***

> The styling follows the developed Figma prototype with only a few minor changes.
> (https://www.figma.com/file/SlROFcUleNGajifj4pbdEW/3500-design-sketch---holo-application-stuff?type=design&node-id=0%3A1&mode=design&t=1O6T0fpyA9sCdtba-1) 

# Physical

The inspiration for the physical prototype was drawn from youtube tutorials that explains the essential theory + equipment required for a functional holographic frame. The core principle involves reflecting the phone screen from a tilted glass screen supported by cardboard. The prototype materials were sourced from Officeowkrs, including glass(from a picture frame), thick paper, and glue. The phone size was measured to determine the dimensions needed for the cardboard prototype and was adjusted accordingly. Below is a snapshot of the cardboard and the glass

<img width="1003" alt="Screenshot 2023-10-27 at 9 04 53 am" src="https://github.com/UQdeco3500/CAAKE/assets/110017386/1c8848d3-da4a-43b8-9c3d-8c71e0e3fb10">

Due to the cardboard’s thin material, it was reinforced with double / triple layers for stability. The first prototype demonstrated successful reflection of the screen onto the glass. However, the phone holder at the top was somewhat flimsy, affecting the phone’s stability during use (as shown below).

<img width="378" alt="Screenshot 2023-10-27 at 9 07 27 am" src="https://github.com/UQdeco3500/CAAKE/assets/110017386/bbbf44dd-cdb9-491e-bf3e-b199c27ba513">



To enhance the structural integrity of the prototype, a thicker cardboard was implemented and the wood framing of the fixture frame (the source of the glass) was used as the top / lid for holding the phone securely. After some ideation in studio sessions, inclusion of a plane at the top to serve as an interactive notification bar was added to encourage regular communication between parents and children. The plane will also include a numerical display that represents a streak concept. To maintain this streak, users are required to exchange photos or videos at least once every 24 hours. If both users consistently maintain this daily interaction, the plane will display the number of consecutive days the streak has been ongoing. The purpose of this design element is to serve as a motivational tool to encourage users to engage in daily communication with each other and keep the streak alive.


Additional user feedback prompted the inclusion of the buttons to control the photo slideshow and video playback. Moreover, the streak concept was refined to become a countdown, indicating the number of days remaining until the next encounter, adding an element of motivation and excitement. After prototype testing, iterative refinement and careful consideration of user feedback, a final product is as shown below.

<img width="629" alt="Screenshot 2023-10-27 at 9 08 35 am" src="https://github.com/UQdeco3500/CAAKE/assets/110017386/c35b4539-4f1b-49f7-95b7-b740e15a4cd0">

