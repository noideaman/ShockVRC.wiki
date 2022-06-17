After importing the unity package to your avatar the list of example parameters will be in Assets/PiBand/Examples/PiBandPramaters

The parameters needed for menu only uses are

* pishock/Type as an int
* pishock/Intensity as a float
* pishock/Duration as a float
* pishock/Target as an int
* pishock/Shock as a bool


if you have an existing menu system add as a sub menu the file Pets from Assets/PiBand/Menu/SubMenus
Pets is a menu of submenus, all using the same one PetSettings in the same folder.
The submenu is just set to change the pishock/Target value when in the submenu its self. this will update the python script so it knows which pishock code to target (0 being the first one in the list from setting up the python script)

![petsmenu](https://user-images.githubusercontent.com/39884745/174223094-426fbd1f-88f2-4458-adb8-a4c80ff3856b.gif)

