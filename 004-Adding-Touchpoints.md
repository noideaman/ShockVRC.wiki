### NOTE: in my testing animating a contact point to disable does not work by disabling the script. But it does work by disabling the game object it is attached to. The toggle in the guide will be using that info to create touch point toggles

Create an empty game object on your avatar. name it anything in this example i will be doing touchpoint0

![addingtouchpoint001](https://user-images.githubusercontent.com/39884745/174228550-d436811e-63d0-48dc-951c-49b288cbefa9.gif)

Add a physbone contact receiver to the newly created game object. and set the root to where you want the touch point to be

Set the parameter to pishock/TouchPoint_* (* being a number starting from 0) the number will line up with the share codes there where set in the touchpoint array

Set if you wish others, your self or both to enable reactions of the touch point.

Set your collision tags. this tells the receiver what it is allowed to react to.

![addingtouchpoint002](https://user-images.githubusercontent.com/39884745/174229019-b8aec7ab-ed03-4eef-bc68-cea9f0cbbd50.gif)

Change the values of the contact receiver to match the size and position you want for the touchpoint

![addingtouchpoint003](https://user-images.githubusercontent.com/39884745/174229293-6f7dfebd-228d-4e9f-9079-c2a661a60237.gif)

## optional 
Create a toggle animation for the touch point

