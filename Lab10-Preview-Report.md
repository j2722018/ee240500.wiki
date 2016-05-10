# Topic
* Motor controls with microcontrollers
* Compass sensors

## Motor controls with microcontrollers
### Introduction
用microcontrollers來motor control有以下好處:
Flash memory provides flexibility that enables developers to use the same microcontroller for multiple applications and to easily upgrade the program during the application's lifetime.
Dedicated peripherals such as high-end PWM modules and ADC are ideal for motor control applications. ....之類

應用有:在冰箱的壓縮機或風扇、洗衣機的幫浦等等

### Related parts of our lab
在2.3會用到speed和direction control

### Questions about the topic or our lab
無

## Compass sensors
### Introduction
Compass sensors會沿著當地磁場指向決定方向，這個方向通常為當地的磁北。因為磁北和真北不相同，所以磁北和真北通常不在一起的。這一當地的偏差被成作磁偏角(declination angle)。簡單說它是磁北和地理北之間的角度差，表示為偏東的或偏西的方向。 

它可能會受到兩種干擾而影響表現出來的數據:
Hard Iron (硬磁干擾)
 固定強度的磁干擾物，例如 sensor 週遭原有的電子零件，例如：喇叭，麥克風，電池，面板，
 金屬屏蔽…等，會釋放出固定的磁力去影響電子羅盤的讀值。必須做校正去做歸零。
Soft Iron (軟磁干擾)
 會改變強度及方向或是可扭曲磁力線的干擾物，例如：電池的用電量變化，使用者的環境，
 週遭原有電子零件的干擾，會依精準度的規格去決定是否需要校正。
### Related parts of our lab
在2.8會用到sensor
### Questions about the topic or our lab
無