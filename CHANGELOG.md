# Changelog
All notable changes to this project will be documented in this file.

## 12/17/2026
### Update
* Update to Unity 6000.3.13f1 (URP 17.3).
* Update to Meta XR SDK v210, Meta XR Audio SDK v209, and Voice SDK 85.0.1.
* Update Unity Pipeline to 1.0.1 and Meta Tutorial Framework to 1.0.7.
* Update the README and in-Editor tutorials for the new Unity and SDK versions.

### Fixes
* Use Unity's configured Android build tools so the Vulkan pipeline cache plugin builds on Unity 6000.3.
* Remove the unnecessary Android Bluetooth permission.
* Replace deprecated MR Utility Kit floor and ceiling APIs.

## 10/12/2026
### Update
* Release 2.0.0.
* Replace the Llama API with the Meta Model API for generating lessons and evaluating spoken answers. Update the sample scene and tutorials, and add request timing and service health indicators.
* Add an optional debug mode for inspecting room scans, lesson progress, and model requests.
* Improve object tracking and lesson generation: keep object labels more stable, prioritize nearby objects the player looks at, and reduce duplicate lessons.
* Retry unanswered spoken-answer checks once without marking them wrong if the service still doesn't reply.
* Add Unity CLI agent skills and the Unity Pipeline package.

## 02/12/2026
### Fixes
* Release 1.0.4. Fix opening system settings from the permission prompt on Horizon OS v85 and later.

## 02/10/2026
### Update
* Release 1.0.3. Add permission prompts and guidance for enabling the camera and microphone.

## 01/29/2026
### Fixes
* Fix Android build errors and update the Android manifest.
* Remove the bundled XR Simulator package and update the in-Editor tutorials.

## 12/18/2025
### Add
* Initial public source release of Spatial Lingo.
