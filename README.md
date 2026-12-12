# Robotic System for Automated Sample Handling and Data Processing

This bachelor’s thesis project at Vilnius University Šiauliai Academy explores how a simulated robot can handle a sample while keeping its identifier linked to the correct analysis result.

The planned workflow uses a virtual UR5 to move a slide from an input rack to a microscope station and then to an output rack. When the slide is placed at the station, a Python service will use the sample ID to select a saved microscopy image. The system will store the analysis result so it can be viewed in a web application. No physical robot or microscope is used.

## Current status

- **Offline image analysis:** A pretrained detector was evaluated on 20 images from a BCCD-derived test split. Predictions were compared with the dataset annotations, and selected disagreements were reviewed separately.
- **Simulator communication:** A basic Visual Components–to–Python HTTP test sent sample ID `S001` and received the same ID in the acknowledgement. Reproducing the test from a saved layout is still pending. The test did not trigger image analysis or store results.
- **Planned work:** Audit the TXL-PBC dataset before evaluation, build the slide-handling sequence, connect slide placement to analysis, and add result storage and a web interface.

The detector counts objects in individual images. These counts are not clinical measurements.
