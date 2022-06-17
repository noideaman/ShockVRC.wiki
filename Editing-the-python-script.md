Adding values to the python script

head into the script folder and open in notepad the pishockasync.py file

Everything that you will need to edit will be under the part below
```
#####################
#change these values#
#####################
```
Your api key can be found [HERE](https://pishock.com/#/account) and clicking on "Generate API key"
Username is the one set [HERE](https://pishock.com/#/account) in the username section
Name can be set to anything

When setup correctly your logs will look like this. The name will take the place of what is sending the command
The username will be shown as the person calling the command over api.

![image](https://user-images.githubusercontent.com/39884745/174221732-b5ccf929-248d-4d0e-a13a-0fc430c65b67.png)

Pets and Targets take an array of share codes, python arrays are stored in a list of ["first value", "second value"]
place as many share codes as you want into this list, it can be 1 share code it can be 500 different share codes.
When using the list it will follow the rule that the first value is grabbed by using the int 0 from your avatar parameter list