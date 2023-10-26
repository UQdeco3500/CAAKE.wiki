DIGITAL: SAM (+ JOLO)

PHYSICAL: CHAI

Based on the outcome produced in the high fidelity prototype, our companion app code based prototype was generated to help visualise the actual app, as well as evaluate the effectiveness of all the actual interactions and how well they align with our project goals. The companion app consists of all of our MVP features, enough to portray the overall process of collecting images and sending it through to the Framilia (holo frame). The stylings were made exactly like our high fidelity prototype.

First of all, we set up all dependencies needed in our project based on our high fidelity prototype.

{ useRef, useState, useContext }: useRef is used to create mutable references to components and their properties. In our code, we use it to create a reference to the camera component (cameraRef). useState is used to declare and manage state variables within our components. such as whether the camera is open, if a picture has been taken, and many more. useContext is used used for managing shared data and application state.

{ SafeAreaView }: used to ensure that our app's content is displayed within safe areas of the device's screen.

{ Camera }: We use the 'expo-camera' library to provide access to the camera component and integrate camera functionality into our app prototype.

{ MediaLibrary } and { ImagePicker }: used to interact with the device's media library and select images from the device's gallery.

{Carousel} and {Pagination}: We are using a carousel to store the image taken or chosen and display the images in a scrollable container. The Pagination component is used to indicate the current position within the carousel.
