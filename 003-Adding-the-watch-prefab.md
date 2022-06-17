It can be useful to see what actual values you are setting for pishock as 0% and 100% does not really tell you how long you have actually set for pi shock

in Assets/piand/Prefabs there are 2 folders a Lite which just holds 3 quads with a simple sprite counter shader to translate values like

0 1 and 2 to shock, vibrate, and beep

0% to 100% to show as 0 seconds to 15 seconds

and the simplest of all 0% to 100% to show as 0% to 100% intensity

# Adding a watch
Drag and drop your prefab of choice to the bottom of your avatar

![adding-band](https://user-images.githubusercontent.com/39884745/174223632-229778d7-5c33-4018-8e44-3cee8af2d4d5.gif)

Move scale and position the prefab to where you want it (example is wrist/arm)

![change-size](https://user-images.githubusercontent.com/39884745/174223990-406af98c-7120-4ebb-bcb9-acb670f792f3.gif)

Then add a parent constraint to the prefab to the bone you wish the prefab to move with

![parent](https://user-images.githubusercontent.com/39884745/174224276-f2b9e4e1-16fa-4d28-b676-7456f35145bd.gif)
# Using example animator
To have the watch update, if you already dont have an active FX layer you can just use the packaged example one in Assets/PiBand/Prefabs/ and use PiBand
![animator-easy](https://user-images.githubusercontent.com/39884745/174224707-8a31ad4b-d0c8-456c-a647-94f02e5b9836.gif)

# Adding to your existing animator

Create the needed parameters in the parameter tab

Create a new layer and set the weight to 1

Copy the states from the example animator to your existing one

repeat for intensity and duration

![animator](https://user-images.githubusercontent.com/39884745/174227774-f3e3fc68-2afc-4f3c-9c07-da6a222b4bd5.gif)


