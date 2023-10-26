DIGITAL: SAM (+ JOLO)

PHYSICAL: CHAI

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
