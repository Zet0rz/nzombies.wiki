This article is about buttons and traps. How they interact with each other and how to configure them.

## Activatable Base

The Activatable base class is the interface subclassed by buttons and traps.
It is an entity that can be activated by using it (Pressing E on it).
It features the following Variables:

|Variable Name        |Type  |Description                                                                                  |
|---------------------|------|---------------------------------------------------------------------------------------------|
|NZName               |String|The name of the activatable, **doesn't** have to be unique                                   |
|ElectricityNeeded    |Bool  |Wether electricity is required or not for activation (default: True)                         |
|RemoteActivated      |Bool  |If set to true this object can only be activated by another object/button and not by using it directly (default: false)|
|Duration             |Float |How long the object should remain active, if set to a negativ number it will remain enabled forever (Default: 60)|
|**(Planned)**OneRound|Bool  |If set to true the object will remain active until the current round ends (default:???)      |
|Cooldown             |Float |How long the object should be disabled after deactivation, if set to a negativ number it will remain disabled forever (Default: 30)|
|Cost                 |Int   |How much points the activation will cost (Default: 0)                                        |
![Example Button](http://i.imgur.com/SMmw3CK.jpg)