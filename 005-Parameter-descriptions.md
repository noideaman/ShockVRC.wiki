# Avatar Only
- pishock/Status : Used to enable disable wrist watch

# Menu Control Of Shock Collars
- pishock/Type : Used to set shock/vibrate/beep on target
- pishock/Duration : used to set how long the Type is ran
- pishock/Intensity : used to set how strong the Type is ran
- pishock/Shock : Used to send the above 3 values to pishock api
- pishock/Target : Used to select which pishock device you want to control

# TouchPoint Values
- pishock/TouchpointState_# : used to enable/disable contact receivers on the avatar (replace # with a number starting at 0)
- pishock/TPType : Used to set shock/vibrate/beep on touch points
- pishock/TPDuration : Used to set how long the Touch Point Type is ran
- pishock/TPIntensity : Used to set how strong the Touch Point Type is ran
- pishock/Touchpoint_# : Is used on the contact receiver, when active the value changes from false to true and will send the above 3 values to the correct pishock device
  