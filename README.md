# vehicle_tracking

Download `CCTV_Vehicle_Counter.html` and open the saved file in Chrome or Edge. Connect your counting folder, start or continue a survey, and open a CCTV video or footage folder. Enter the date and time shown on the video.

1. Open **Auto-count incoming** and choose the direction vehicles move in the preview. For a diagonal crossing, choose **Draw my own line**, click both endpoints, then click the incoming destination side.
2. Verify the green arrow and the clip's start time, then click **Scan video**. Select **All videos loaded for this camera** to work through a footage folder using the same camera view.
3. Review each crossing and select a survey category. Move the preview slider and use **Add incoming vehicle at preview time** for a missed crossing. Save the clip, then use **Finish & save** to write the `Tally_15min` Excel sheet.

The built-in detector requires internet access to load. It suggests Motor bike and Car/Jeep/Pickup and leaves other detected vehicle types for review. To suggest all ten survey categories automatically, load a compatible MediaPipe object detection `.tflite` model trained with the category names shown in the counter. Coach permit status requires evidence visible in the footage or a separate permit reference.
