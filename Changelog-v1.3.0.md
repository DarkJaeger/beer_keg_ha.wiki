# Changelog v1.3.0

Release notes...



🛠️ Beer Keg HA Integration – Release v1.3.0

This release introduces a major overhaul of the integration, focusing on stability, usability, and Home Assistant–native configuration workflows.

The calibration workflow has been completely redesigned, along with new UI helpers, improved smoothing, reliable unit selection, and extensive bug fixes.



🚀 New Features

1\. New Calibration Workflow (Service-Driven)

The old dynamic per-keg number/text entities have been replaced with a clean, consistent, and reliable calibration workflow using a single service:



beer\_keg\_ha.calibrate\_keg



This service now accepts:



id



name



full\_weight



weight\_calibrate



temperature\_calibrate



This dramatically simplifies calibration and prevents issues caused by auto-generated entity IDs.



2\. New UI Helper Entities (Always Created)

To support a user-friendly Lovelace interface, the integration now auto-creates static inputs:



Entity | Purpose -- | -- input\_text.keg\_cal\_id | Selected keg ID input\_text.keg\_cal\_name | Keg name override input\_number.keg\_cal\_full\_weight | Full weight (kg) input\_number.keg\_cal\_weight\_cal | Weight calibration input\_number.keg\_cal\_temp\_cal | Temperature calibration

These helpers always exist, making the UI simple, predictable, and compatible with dashboards.



3\. New Persistent Per-Keg Config Storage

We now store user keg metadata safely in prefs\_store, including:



Name override



Full weight override



Weight calibration



Temperature calibration



OG / SG (future support)



Kegged date



Expiration date



This data now:



Survives restarts



Is not overwritten by websocket data



Syncs correctly with the server on calibration



4\. Updated Smoothing \& Filtering Controls

Two global number entities now work reliably:



number.beer\_keg\_noise\_deadband\_kg



number.beer\_keg\_smoothing\_alpha



Fixes include:



Proper min/max/step



Actual use in \_publish\_keg



Persistence across restart



No longer stuck in "unavailable"



5\. Display Unit Selects Fully Working

The following selects are stable and persist properly:



select.keg\_weight\_unit (kg/lb)



select.keg\_temperature\_unit (°C/°F)



select.keg\_volume\_unit (oz/ml)



Selecting units now updates all sensors instantly.



🧹 Fixes \& Improvements

✔ Major rewrite of \_publish\_keg

Properly preserves calibration values



Prevents UI values from reverting



Fixes default seeding (19kg, 0.15, 0.0)



Full weight no longer resets unexpectedly



Keeps existing keg metadata safely intact



✔ Prevents duplicated entities (\*\_2, \*\_3)

✔ Calibration now works correctly after full reinstall

✔ Keg device list now refreshes reliably

✔ Eliminated old leftover broken helpers from earlier versions

✔ Reduced Lovelace card complexity (no dynamic entity names)

🧪 Compatibility Notes

Works on latest Home Assistant 2025.x



No yaml editing required



Existing dashboards remain compatible



Old configuration files are auto-cleaned on reinstall



📄 Example Lovelace Calibration Card

A working calibration card now looks like:



type: entities

entities:

&nbsp; - input\_text.keg\_cal\_id

&nbsp; - input\_text.keg\_cal\_name

&nbsp; - input\_number.keg\_cal\_full\_weight

&nbsp; - input\_number.keg\_cal\_weight\_cal

&nbsp; - input\_number.keg\_cal\_temp\_cal

&nbsp; - type: button

&nbsp;   name: Save Calibration

&nbsp;   icon: mdi:content-save

&nbsp;   tap\_action:

&nbsp;     action: call-service

&nbsp;     service: beer\_keg\_ha.calibrate\_keg

🏁 Summary

This release modernizes the Beer Keg integration for Home Assistant, making calibration reliable, user-friendly, and fully persistent.

It eliminates earlier entity issues, improves smoothing logic, and introduces a stable, predictable UI pathway.

