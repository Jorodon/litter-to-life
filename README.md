# Litter to Life

A six-person Unity VR project about restoring a damaged environment. Players draw objects, a local classifier interprets each sketch, and supported predictions can trigger changes in the world.

[Watch the drawing demo](https://youtu.be/PxvH0_Quqto?t=173) · [Read the integration case study](https://jordontaylor.dev/projects/litter-to-life/)

## How the sketch reaches the scene

1. [VRDrawingCanvas](Assets/AI/Scripts/VRDrawingCanvas.cs) records the drawing.
2. [QuickDrawClassifier](Assets/AI/Scripts/QuickDrawClassifier.cs) crops to the ink, prepares a 28 × 28 input and runs the ONNX model locally on the CPU.
3. [PredictionReceiver](Assets/AI/Scripts/PredictionReceiver.cs) checks the predicted label and a configurable minimum confidence before invoking its Unity event. [DrawingUIController](Assets/AI/Scripts/DrawingUIController.cs) handles player feedback.

Jordon Taylor worked on the [drawing and inference integration](https://github.com/Jorodon/litter-to-life/commit/f9f1f169a20ebb8a8450801fdc2da09b04a92886) within the team. An interaction threshold controls which predictions trigger a response. Measuring model accuracy would require a separate labeled evaluation.

## Inspect the project

The [project version](ProjectSettings/ProjectVersion.txt) is Unity 6000.3.16f1. Open the repository root as a Unity project using that editor version. Start with the scripts above and check their assigned scene references before testing an interaction. The recording demonstrates the interaction without requiring a local VR setup.

