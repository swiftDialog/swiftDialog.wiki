_**ℹ️ Inspect Mode is still a work in progress in prep for v3.0 release - more documentation and features to come 🙂
If you have a suggestion or feedback, please file a request**_

****

Inspect mode is a v3.0 feature that takes a json configuration file, connect predefined set of apps with filesystem detection and display the UI progress.

When launched in inspect mode, swiftDialog starts monitoring the predefined paths. For example if a defined path represents an app, when the app appears the UI will update automatically.

The UX is pre defined and organised as “presets” with a bit more limited design options than you're used to.

## Quick Example

Copy the following json to an appropriate location as `apps_config.json`:

```json
{
  "title": "Enrollment Progress Screen - Preset 1",
  "message": "Installing Office applications",
  "preset": "preset1",
  "icon": "/Library/Application Support/Dialog/Dialog.app",
  "iconsize": 120,
  "size": "compact",

  "cachePaths": [
    "/Library/Managed Installs/Cache",
    "/Library/Application Support/AirWatch/Data/Munki/Managed Installs/Cache",
    "/Library/Application Support/JAMF/Reciepts"
  ],
  
  "sideMessage": [
    "This Enrollment includes essential productivity applications.",
    "The installation progress is automatically monitored.",
    "Please wait until all applications are completely installed.",
    "Your device will be ready for productive work once complete."
  ],
  "sideInterval": 8,
  
  "highlightColor": "#FF904C",
  "popupButton": "Installation Details...",
  
  "button1Text": "Please wait...",
  "button1Disabled": true,
  "button2Text": "Restart Later", 
  "button2Disabled": false,
  "button2Visible": true,
  "buttonStyle": "center",
  "autoEnableButton": true,
  
  "items": [
    {
      "id": "outlook",
      "displayName": "Microsoft Outlook",
      "guiIndex": 0,
      "paths": ["/Applications/Microsoft Outlook.app"],
      "icon": "https://apse2.ics.services.jamfcloud.com/icon/hash_a2bbe84f741a9fd7b524e5277467d84886545c04f6d3ea82dedbbca11adc3a57"
    },
    {
      "id": "excel",
      "displayName": "Microsoft Excel", 
      "guiIndex": 1,
      "paths": ["/Applications/Microsoft Excel.app"],
      "icon": "https://apse2.ics.services.jamfcloud.com/icon/hash_953c93b6a3d8b315733a3c6c8f01cf84306f76e53ed213216a22d7387dd24b17"
    },
    {
      "id": "word",
      "displayName": "Microsoft Word",
      "guiIndex": 2, 
      "paths": ["/Applications/Microsoft Word.app"],
      "icon": "https://apse2.ics.services.jamfcloud.com/icon/hash_a47fd5bb8f553b3eb62eef7ac7f732b2d96554327bd8365e7d8c7d569ee62a07"
    },
    {
      "id": "teams",
      "displayName": "Microsoft Teams",
      "guiIndex": 3,
      "paths": ["/Applications/Microsoft Teams.app"],
      "icon": "https://apse2.ics.services.jamfcloud.com/icon/hash_ddaf0a68208164124968f2682598638511f5f277a5924b05be24fc87e2e36fb3"
    },
    {
      "id": "powerpoint",
      "displayName": "Microsoft PowerPoint",
      "guiIndex": 4,
      "paths": ["/Applications/Microsoft PowerPoint.app"],
      "icon": "https://apse2.ics.services.jamfcloud.com/icon/hash_624c894823f7493dd8860f5cf7cc6c1dd49b09cd67c86aae61edc1d188a158d9"
    },
    {
      "id": "onenote", 
      "displayName": "Microsoft OneNote",
      "guiIndex": 5,
      "paths": ["/Applications/Microsoft OneNote.app"], 
      "icon": "https://apse2.ics.services.jamfcloud.com/icon/hash_0e78dd0798dad53052eda3fdaec736c07ea10b6d9322cf747dcd52ae8530eaf6"
    },
    {
      "id": "edge",
      "displayName": "Microsoft Edge",
      "guiIndex": 6,
      "paths": ["/Applications/Microsoft Edge.app"],
      "icon": "https://apse2.ics.services.jamfcloud.com/icon/hash_e8696f8104ff3ee2f3027faeffe9a6b541cfcaf6a24144d2da886cead0408477"
    }
  ],
  
  
  "_documentation": {
    "description": "Preset 1 configuration for Microsoft Office installation monitoring",
    "preset_style": "Traditional list view with side messages",
    "features": [
      "Classic vertical list layout",
      "Rotating side messages with information",
      "Installation progress tracking",
      "Auto-enable button when complete",
      "Corporate styling with Microsoft branding colors"
    ],
    "usage": "DIALOG_INSPECT_CONFIG=apps_config.json dialog --inspect-mode",
    "target_use_case": "Standard enterprise software enrollment monitoring"
  }
}
```

Then launch swiftDialog with the following:

`DIALOG_INSPECT_CONFIG=apps_config.json dialog --inspect-mode`

<img width="912" height="744" alt="image" src="https://github.com/user-attachments/assets/2e62850d-8711-4e38-bf14-df7581048864" />

Experiment with setting `"preset": "preset2"` and `"preset": "preset3"` to see other preset types:
