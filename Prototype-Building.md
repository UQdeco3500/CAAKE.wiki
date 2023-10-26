## DIGITAL: SAM (+ JOLO)

## Building Decision

Based on the outcome produced in the high fidelity prototype, a code based prototype was generated to help visualise the our companion app, as well as evaluate the effectiveness of the app functionality interactions and how well they align with our project goals. The companion app consists of all of our MVP features, enough to portray the overall process of collecting images and sending it through to the Framilia (holo frame). The stylings were made exactly like our high fidelity prototype.

We choose to code with React Native because it is well-suited for rapid prototyping. It allows us to quickly create a functional prototype of the app, allowing users to visualise and test the design and functionality early in the development process. Additionally, React Native allows us to see immediate results as we make changes, which accelerates the development process. This feature is valuable for quickly iterating on the app's design and functionality as we have a very time limited schedule on this project. Lastly, React Native allows the creation of reusable UI components and libraries. Thus, simplifies our development and design, allowing us to build a consistent and aesthetically pleasing user interface.

## Production Stage

### Setting up dependencies

{ useRef, useState, useContext }: useRef is used to create mutable references to components and their properties. In our code, we use it to create a reference to the camera component (cameraRef). useState is used to declare and manage state variables within our components. such as whether the camera is open, if a picture has been taken, and many more. useContext is used used for managing shared data and application state.

{ SafeAreaView }: used to ensure that our app's content is displayed within safe areas of the device's screen.

{ Camera }: We use the 'expo-camera' library to provide access to the camera component and integrate camera functionality into our app prototype.

{ MediaLibrary } and { ImagePicker }: used to interact with the device's media library and select images from the device's gallery.

{Carousel} and {Pagination}: We are using a carousel to store the image taken or chosen and display the images in a scrollable container. The Pagination component is used to indicate the current position within the carousel.

## PHYSICAL:

The inspiration for the physical prototype was drawn from youtube tutorials that explains the essential theory + equipment required for a functional holographic frame. The core principle involves reflecting the phone screen from a tilted glass screen supported by cardboard. The prototype materials were sourced from Officeowkrs, including glass(from a picture frame), thick paper, and glue. The phone size was measured to determine the dimensions needed for the cardboard prototype and was adjusted accordingly. Below is a snapshot of the cardboard and the glass

<img width="1003" alt="Screenshot 2023-10-27 at 9 04 53 am" src="https://github.com/UQdeco3500/CAAKE/assets/110017386/1c8848d3-da4a-43b8-9c3d-8c71e0e3fb10">

Due to the cardboard’s thin material, it was reinforced with double / triple layers for stability. The first prototype demonstrated successful reflection of the screen onto the glass. However, the phone holder at the top was somewhat flimsy, affecting the phone’s stability during use (as shown below).

<img width="378" alt="Screenshot 2023-10-27 at 9 07 27 am" src="https://github.com/UQdeco3500/CAAKE/assets/110017386/bbbf44dd-cdb9-491e-bf3e-b199c27ba513">



To enhance the structural integrity of the prototype, a thicker cardboard was implemented and the wood framing of the fixture frame (the source of the glass) was used as the top / lid for holding the phone securely. After some ideation in studio sessions, inclusion of a plane at the top to serve as an interactive notification bar was added to encourage regular communication between parents and children. The plane will also include a numerical display that represents a streak concept. To maintain this streak, users are required to exchange photos or videos at least once every 24 hours. If both users consistently maintain this daily interaction, the plane will display the number of consecutive days the streak has been ongoing. The purpose of this design element is to serve as a motivational tool to encourage users to engage in daily communication with each other and keep the streak alive.


Additional user feedback prompted the inclusion of the buttons to control the photo slideshow and video playback. Moreover, the streak concept was refined to become a countdown, indicating the number of days remaining until the next encounter, adding an element of motivation and excitement. After prototype testing, iterative refinement and careful consideration of user feedback, a final product is as shown below.

<img width="629" alt="Screenshot 2023-10-27 at 9 08 35 am" src="https://github.com/UQdeco3500/CAAKE/assets/110017386/c35b4539-4f1b-49f7-95b7-b740e15a4cd0">

