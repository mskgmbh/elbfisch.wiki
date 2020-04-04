# Open Source Ventilator for Corona Patients
We are working on a solution to a rising problem during the Corona crisis - the insufficient number of ventilation machines available to help patients in need.

Our initial approach is to 3D print all passive parts and use easily accessible hardware for sensors/actors. The controls could run on Raspberry Pi's via a control panel.

## **What we can provide**

We have 2 engineers and 2 programmers that can provide the following:
* Formulation of the basic physiological principles of ventilation
* Derivation of appropriate specs for motors, valves, software
* Development of the circuit diagram
* Programming of a the control software based on **elbfisch**
* Programming of a user interface

## **Where we will need support**
### **3D printing expertise**
  1.  Development and construction of CAD models
  2.  Choosing appropriate filaments
### **Medical expertise**
  1. Which parts of a ventilator are absolutely neccessary for specific use on COVID-19 patients

## What our goal is
Ultimately we don't want to go into production but make the following availale freely to anyone:
* Parts list
* CAD files for 3D printing
* Source code
* Circuit diagram
* Assembly instructions
* User manual

## What we have so far (as of 29.03.2020)
So far we have discussed basic priniples of the idea such as ventilation principles, software architecture, hardware configuration. We have also had first successes in networking with other players in this field.
We are planning on having our first prototype of the mechanical system built by the end of next week.
[**And here it is, our first prototype**](https://youtu.be/wZgsiP-z9nk)

## Who is in on this
* A team of product design students who have access to 3D printing systems and CAD modelling software.
* A trained medical expert with many years of experience in the field.

## Progress
* **Idea 1:(partly rejected due to hygiene concerns)** 3D print inner shells for ventilation bags with elastic filament and add outer lining by using heat shrink tubing
* **Idea 2:(committed)** Given that ventilation bags may be relatively easily available, a pressure chamber around the ventilation bag connected to the hospitals proprietary air pressure system could provide an easily controllable and linear pressure to the ventilation system. A [prototype](https://youtu.be/wZgsiP-z9nk) for this approach  been built.
* **Idea 3:(committed)** We are now also working on a "small" solution for NIV (CPAP) ventilation which will bypass the use of a ventilation bag as a whole. Such a device can be more easily produced and may be used for patients who can breathe themselves to some extent (please refer to "Regulatory Issues").

* We are building a [glossar](https://github.com/mskgmbh/elbfisch/wiki/Glossar-for-Ventilation-project) of useful medical terminology to describe the problem and our approach more precisely

## What's next?
(as of 04.04.2020) 
* Having tested our first [prototype](https://youtu.be/wZgsiP-z9nk), we are now troubleshooting minor mechanical issues. We will build a bigger chamber that will provide enough room for the AMBU bag.
* We are also introducing a second pressure sensor near the mask in order to find the relationship between the pressure in the chamber and the pressure at the mask. Also, a flow meter is being added to monitor the flow and change the pressure output accordingly.

## Regulatory issues
We are aware of the UK's minimum requirements for building such a device (https://www.gov.uk/government/publications/coronavirus-covid-19-ventilator-supply-specification/rapidly-manufactured-ventilator-system-specification).
Our goal of course is to meet these specifications in the interest of the patients well-being. For our invasive, pressure controlled ventilator we are consulting medical experts in our development process and thus make sure, that a practitioner working with our device will find everything they need to treat the patient appropriately. Our NIV device will not meet these standards because of the differences in functionality, i.e. there will be no function to set the breathing frequency as the patient is setting it themselves. During further development and in our publication we will outline **every** diversion from the UK's specifications so the hospitals can judge themselves if the device may be put to use.
However, we want to stress that we have 30 years of experience in programming of control software and have extensive expertise in developing fail-safe and self-monitoring software. Additionally we only use industry standard hardware with extremely high reliability. We will consult medical professionals and medical technicians to validate our device before publishing it as finished.

By abiding to all of these points, we hope we can make a viable contribution to this world crisis and add to the stream of brilliant ideas to alleviate some of the strains put on medical systems around the world.

## Please help
This is a work in progress so if we missed anything, please let us know.