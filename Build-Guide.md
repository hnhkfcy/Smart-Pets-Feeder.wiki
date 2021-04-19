This page aims to help you get your first automatic pet feeder. If you have any suggestions or comments on this project, feel free to leave a comment or contact us directly!

## Components

The full BOM is given below:

* 10 x planks (10cm x 20cm): £3.29 - ebay
* 2 x round planks (5cm diameter): £0.50 - ebay
* 1 x paper tube (Inner diameter 5cm): £0.38 - ebay
* 2 x HX711: £17.98 - ebay
* 2 x TAL220B: £21.90 - ebay
* 1 x Uln2003: £1.99 - amazon
* 1 x Step Motor: £3.99 - amazon
* 1 x Usb Camera: £29 - thepihut
* 1 x RaspberryPi 4B:  £45 - rs-online

### Grand total cost: £124.03

## Mechanical Build


## You will need:

*  [3D-printing](https://www.shapeways.com/business/3d-printing-services/?adgroup_id=120027049116&campaign_id=12607958069&gclid=Cj0KCQjwmcWDBhCOARIsALgJ2QcwmNZffgddThWcYH-9hcUdpckWtVPzAW5nqObyYgK9VBfsR2Dp1cQaAvbLEALw_wcB&target_id=kwd-685410368&utm_campaign=UK_3D-printing_Desktop_Exact&utm_content=509104377827&utm_medium=3D-printing&utm_source=adwords&utm_term=3d%20printing%20service)
*  [Model Building Kit Tools](https://www.amazon.co.uk/Gundam-Building-Assemble-Repairing-Fixing/dp/B08DV1RQZF/ref=sr_1_1_sspa?dchild=1&keywords=Model+building+diy+tools&qid=1618822877&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEzNFI0V1pUR1I5SFYyJmVuY3J5cHRlZElkPUEwMzI5MjY0TDFNWlNTSEQzMDBIJmVuY3J5cHRlZEFkSWQ9QTA1MjAyOTYxREhYSlEyRFVYSktFJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==)
* [Planks](https://www.amazon.co.uk/Clas-Ohlson-Whitewood-Warp-Resistant-Edge-Laminated/dp/B08B1R1Y3P/ref=asc_df_B08B1R1Y3P/?tag=googshopuk-21&linkCode=df0&hvadid=447163472133&hvpos=&hvnetw=g&hvrand=13141452539728557175&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9046551&hvtargid=pla-925355368073&psc=1&tag=&ref=&adgrpid=105563454404&hvpone=&hvptwo=&hvadid=447163472133&hvpos=&hvnetw=g&hvrand=13141452539728557175&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9046551&hvtargid=pla-925355368073)
* [Paper tubes](https://www.amazon.co.uk/Craft-Rolls-24-Pack-Cardboard-Crafts/dp/B07C1FY1B2/ref=sr_1_4_sspa?dchild=1&keywords=paper+tubes&qid=1618822605&sr=8-4-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyV1RUWjMzSVVUVkE3JmVuY3J5cHRlZElkPUEwODk2MzcyMkZWRTlaWlNXOTNZRiZlbmNyeXB0ZWRBZElkPUEwNDE3ODAyM0lLQlFaTEQzODY1UiZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=)



## Build

1.Cut the planks into fitting size (1x 10cm x 10cm, 5 x 10cm x 11cm, 4 x 10cm x 20cm).

2.Tilt and cut the paper tube vertically so that it can rest on the plank to form an exit downwards. Cut a hole of the right size in one of the 10cmx11cm boards.Glue them together with glue.Use the tool to make a trapezoidal opening in the two round planks.

<div align=center><img width="600" height="400" src="https://github.com/hnhkfcy/Smart-Pets-Feeder/blob/master/Docs/Plankcombine.png"/>

<div align=left>3.Glue the planks to form a box and a support part under the box. Make one round plank fixed to the exit of the tube. The other one with the 3d printed part and the motor forms the switch and then use the remaining material to make a support frame for the switch.

<div align=center><img width="600" height="400" src="https://github.com/hnhkfcy/Smart-Pets-Feeder/blob/master/Docs/Switch.png"/>


<div align=left>Now you have built the mechanical structure, let's move on to the Electronic build!


## Electronic build

## You will need:
* [TAL220B](https://www.sparkfun.com/products/14729)
* [HX711](https://www.amazon.co.uk/Weighting-Half-bridge-Amplifier-Bathroom-Arduino/dp/B07FMN1DBN/ref=sr_1_1_sspa?adgrpid=52942215837&dchild=1&gclid=Cj0KCQjwmcWDBhCOARIsALgJ2QdWy6OXk4GOaqIlU1PSPwmuxa_hkNtX2Z8Hue4HIUpGyRnexFG7HVsaAi6dEALw_wcB&hvadid=259046162843&hvdev=c&hvlocphy=9046551&hvnetw=g&hvqmt=e&hvrand=16638470403446013995&hvtargid=kwd-327727690284&hydadcr=22925_1807003&keywords=hx711&qid=1618090787&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyT1U3VjUwOVUxSlRJJmVuY3J5cHRlZElkPUEwNDk3MjY2MlpNRzRMVFRIVE9XMiZlbmNyeXB0ZWRBZElkPUEwNzgyMjM1MTNDMVNDV0ZBOTE4TiZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=)
* [Uln2003](https://www.amazon.co.uk/HALJIA-4-Phase-Stepper-ULN2003-Arduino/dp/B01DM8N9HW/ref=sr_1_3?dchild=1&keywords=uln2003&qid=1618822358&s=electronics&sr=1-3)
* [RaspiberryPi-4b](https://uk.rs-online.com/web/p/raspberry-pi/1822096/?gclid=Cj0KCQjwmcWDBhCOARIsALgJ2Qd6O_jaYRwutcGjO6Z8gKUe2f2h8pY3Nm23oHlLHghdNgyNjcCPtfkaAu29EALw_wcB&gclsrc=aw.ds)
* [StepMotor](https://www.mouser.co.uk/ProductDetail/Digilent/290-028?qs=2BBkhzTa%2F3DNnJbFjunbOw%3D%3D&mgh=1&vip=1&gclid=Cj0KCQjwmcWDBhCOARIsALgJ2QfzMtD2H3DoQ3uohFrVHCupWfeFwlW2XJY-3zUgsTIHqVt9wqRYIVAaAkdoEALw_wcB)
* [USB-Camera](https://thepihut.com/products/8mp-1080p-usb-camera-module-1-4-cmos-imx219-mini-uvc?variant=32111049310270&currency=GBP&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&gclid=Cj0KCQjwmcWDBhCOARIsALgJ2QczZxWO2GCtOTogRhd8Ozcjkz3XR-NHFeFaJuQIphNty8UBRW5rmcEaAtmgEALw_wcB)
## Build

1.Install the sensor in the appropriate place on the model by referring to the diagram below.

<div align=center><img width="800" height="800" src="https://github.com/hnhkfcy/Smart-Pets-Feeder/blob/master/Schematics/Rough_drawing.png"/>

<div align=left>2.Connect the sensor, ADC and gpio according to the diagram below.

<div align=center>
<img width="900" height="800" src="https://github.com/hnhkfcy/Smart-Pets-Feeder/blob/master/Schematics/GPIO_Connections.png"/>


<div align=left>Finished! Now you can try to test every unit of the system or run the whole project!
