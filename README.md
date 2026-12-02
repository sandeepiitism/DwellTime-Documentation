# RetailSight AI

**Version:** V1 (RetailSight V1)  
**Platform:** Snowflake Native App with Streamlit in Snowflake  
**Purpose:** Consumer-video person detection and frame-level analytics

## Overview

RetailSight AI lets a consumer analyze an MP4 video in their own Snowflake account. The Streamlit interface accepts an uploaded MP4 or registers an MP4 already in the application's video stage, extracts approximately one frame per second, runs a packaged YOLOv8n ONNX model to detect people, and displays annotated frames and detection analytics.

The results are generated from the consumer's selected video, **not from a fixed provider detection dataset**. No camera or zone metadata references are required in this version.

### Implemented capabilities

- Upload an MP4 video or register a previously staged MP4.
- View video history and pipeline status.
- Extract sampled frames and run person detection using packaged ONNX model inference.
- View the original video and an annotated **GIF preview** of sampled frames (not an encoded output video).
- Review total detections, peak and average people per sampled frame, mean detection confidence, and percentage of sampled frames containing people.
- Explore people counts over time, occupancy buckets, confidence distribution, and a 10-by-10 image-coordinate detection heatmap.
- Browse annotated frames and download detection records as CSV.

**Scope:** This version does **not** perform persistent person tracking, person re-identification, individual dwell-time calculation, store-zone occupancy, behavior classification, frame descriptions, or conversational analytics. Repeated detections of the same person across frames are counted separately. The spatial heatmap is based on bounding-box centers in the image, not a calibrated floor plan.

## Install from Snowflake Marketplace

1. In Snowsight, open **Data Products > Marketplace** and find the provider's **RetailSight AI** listing (use the actual published listing name).
2. Select **Get** and follow the installation prompts to create the application in your Snowflake account.
3. Use a role authorized to manage the installed application and grant its application role to an appropriate consumer role. Substitute the actual installed application name and consumer role:

   ```sql
   GRANT APPLICATION ROLE <installed_app_name>.APP_USER TO ROLE <consumer_role>;
   ```

4. Select an available Snowflake warehouse in Snowsight and open the installed application's **RetailSight AI** Streamlit interface.
5. Upload an MP4 or register a staged MP4 and select **Analyze Video (Detection Stage)**.

Consumers do **not** create an application package, run `CREATE APPLICATION ... FROM APPLICATION PACKAGE`, clone a repository, install local Python packages, or provide Snowflake account passwords to use the Marketplace app.

### Consumer prerequisites

- A Snowflake account and access to the Marketplace listing.
- An authorized role for installing/configuring the app and access to a suitable running warehouse.
- An MP4 video containing a decodable video stream and valid frame rate. The UI advertises a **200 MB per-file upload limit**; this is a Streamlit UI limit, not a validated maximum processing capacity.
- Sufficient warehouse capacity, execution time, and storage for the selected video and extracted frame images.

The implementation accepts **MP4 only**. The video must be decodable by the packaged `av` library. The model uses CPU ONNX Runtime inference. Performance and supported codecs depend on the consumer's runtime and the supplied video; no throughput or accuracy guarantee is implied.

## Quick start: analyze your own video

1. Open **RetailSight AI** in Snowsight. The main panel initially asks you to upload or register a video.
2. In the left sidebar under **1. Video Upload**, choose an `.mp4` file and click **Upload Video**. The application stages the file and registers it in `APP_DATA.VIDEO_TABLE` with status `UPLOADED`.
3. Alternatively, expand **Or pick a file already on the stage**, select an existing MP4 and click **Register video**. This registers a staged file; it does not upload a new file.
4. Under **Video History**, select the registered video.
5. Click **Analyze Video (Detection Stage)**. The application calls frame extraction followed by person detection.
6. When processing finishes, the status is `COMPLETED`. Inspect the original video, annotated GIF, KPI cards, **Overview**, **Frame Explorer**, and **Detections** tabs. Use **Download CSV** to export detection rows.

A video containing no detectable people may still complete successfully with zero detections. The analytics represent sampled frames rather than every original video frame.

### Pipeline and status behavior

| Stage | Action | Result |
| --- | --- | --- |
| Video Upload | Stage/register consumer MP4 | `UPLOADED` |
| Frame Extraction | `APP_CODE.PROCESS_VIDEO` | `FRAMES_READY` |
| Detection Stage | `APP_CODE.RUN_YOLO_INFERENCE` | `COMPLETED` |
| Analytics Ready | Read detection and frame tables | Dashboard available for completed video |

Intermediate statuses `EXTRACTING` and `INFERRING` are used during processing. The Analyze button is enabled for `UPLOADED` and `FRAMES_READY` videos; completed videos are not reprocessed through that button. A failed procedure may require administrative troubleshooting before retrying.

## Inputs and data contract

**Consumer input:** one MP4 file, uploaded in the Streamlit UI or present in `APP_DATA.VIDEO_STAGE` and registered through the UI. No consumer-owned camera, zone, or detection table is required. The app generates its own inventory, frame, and detection records.

The app creates these internal objects during installation:

| Object | Type | Purpose |
| --- | --- | --- |
| `APP_DATA.VIDEO_STAGE` | Internal stage | Stores uploaded MP4 files |
| `APP_DATA.FRAME_STAGE` | Internal stage | Provisioned for frames; current extractor stores frame bytes in a table instead |
| `APP_DATA.VIDEO_TABLE` | Table | Video inventory, metadata and status |
| `APP_DATA.FRAME_TABLE` | Table | Sampled frames, timestamps and JPEG bytes |
| `APP_DATA.DETECTION_TABLE` | Table | YOLO person bounding boxes and confidence |
| `APP_CODE.PROCESS_VIDEO(VARCHAR)` | Python stored procedure | Extracts approximately one frame per second |
| `APP_CODE.RUN_YOLO_INFERENCE(VARCHAR)` | Python stored procedure | Runs person detection and stores results |
| `APP_CODE.RETAILSIGHT_UI` | Streamlit | Consumer user interface |

### Internal table schemas

These are application-owned tables created by `setup.sql`. Consumers **do not** need to create them manually.

**`APP_DATA.VIDEO_TABLE`**

| Column | Snowflake type | Description |
| --- | --- | --- |
| `VIDEO_ID` | `VARCHAR(100)` NOT NULL | Generated 32-character hexadecimal video ID |
| `VIDEO_FILE` | `VARCHAR(500)` NOT NULL | Original or registered file name |
| `VIDEO_STAGE_PATH` | `VARCHAR(1000)` NOT NULL | Stage path, e.g. `@APP_DATA.VIDEO_STAGE/abc.mp4` |
| `CAMERA_ID` | `VARCHAR(100)` | Optional field; UI does not populate it |
| `STORE_ID` | `VARCHAR(100)` | Optional field; UI does not populate it |
| `FPS` | `FLOAT` | Decoded video frame rate |
| `DURATION_SECONDS` | `FLOAT` | Derived video duration |
| `FRAME_WIDTH`, `FRAME_HEIGHT` | `NUMBER(10,0)` | Video resolution |
| `STATUS` | `VARCHAR(30)` | Processing status; defaults to `UPLOADED` |
| `CREATED_AT` | `TIMESTAMP_NTZ` | Inventory creation timestamp |

**`APP_DATA.FRAME_TABLE`**

| Column | Snowflake type | Description |
| --- | --- | --- |
| `FRAME_ID` | `VARCHAR(150)` NOT NULL | Frame identifier |
| `VIDEO_ID` | `VARCHAR(100)` NOT NULL | Associated video |
| `FRAME_NUMBER` | `NUMBER(10,0)` NOT NULL | Source frame index |
| `FRAME_TIMESTAMP_SECONDS` | `FLOAT` | Time from start of video |
| `FRAME_FILE` | `VARCHAR(500)` NOT NULL | Generated JPEG file name |
| `FRAME_STAGE_PATH` | `VARCHAR(1000)` | Optional; not populated by current extractor |
| `FRAME_WIDTH`, `FRAME_HEIGHT` | `NUMBER(10,0)` | Frame resolution |
| `FRAME_IMAGE` | `BINARY` | JPEG image bytes |
| `CREATED_AT` | `TIMESTAMP_NTZ` | Frame creation timestamp |

**`APP_DATA.DETECTION_TABLE`**

| Column | Snowflake type | Description |
| --- | --- | --- |
| `DETECTION_ID` | `VARCHAR(150)` NOT NULL | Detection identifier |
| `VIDEO_ID` | `VARCHAR(100)` NOT NULL | Associated video |
| `FRAME_ID` | `VARCHAR(150)` NOT NULL | Associated frame |
| `FRAME_NUMBER` | `NUMBER(10,0)` | Source frame index |
| `MODEL_NAME` | `VARCHAR(200)` | `yolov8n.onnx` |
| `CLASS_ID` | `NUMBER(10,0)` | Person class `0` |
| `CLASS_NAME` | `VARCHAR(100)` | `person` |
| `CONFIDENCE` | `FLOAT` | Detection confidence |
| `BBOX_X1`, `BBOX_Y1`, `BBOX_X2`, `BBOX_Y2` | `FLOAT` | Pixel-space bounding-box corners |
| `DETECTED_AT` | `TIMESTAMP_NTZ` | Detection creation timestamp |

The inference implementation uses a confidence threshold of **0.40**, non-maximum suppression IoU threshold of **0.45**, and **640 × 640** model input. It processes sampled frame images with the packaged `yolov8n.onnx` model and stores **person-only** detections.

## SQL usage and validation

The Streamlit UI performs normal workflow operations. The following SQL examples are for users with the necessary privileges and for reviewers validating the installed application. Replace `<installed_app_name>` and `<video_id>` with actual values. SQL access to app-owned tables and procedures is controlled by the `APP_USER` application role and the grants in the package.

```sql
-- Run from an authorized consumer role and warehouse.
USE ROLE <consumer_role>;
USE WAREHOUSE <warehouse_name>;

-- Inventory of uploaded/registered videos.
SELECT VIDEO_ID, VIDEO_FILE, STATUS, FPS, DURATION_SECONDS, CREATED_AT
FROM <installed_app_name>.APP_DATA.VIDEO_TABLE
ORDER BY CREATED_AT DESC;

-- Extract frames from an UPLOADED video.
CALL <installed_app_name>.APP_CODE.PROCESS_VIDEO('<video_id>');

-- Run inference after frame extraction (FRAMES_READY).
CALL <installed_app_name>.APP_CODE.RUN_YOLO_INFERENCE('<video_id>');

-- Confirm consumer-video results.
SELECT VIDEO_ID, COUNT(*) AS DETECTIONS,
       COUNT(DISTINCT FRAME_ID) AS FRAMES_WITH_DETECTIONS
FROM <installed_app_name>.APP_DATA.DETECTION_TABLE
WHERE VIDEO_ID = '<video_id>'
GROUP BY VIDEO_ID;

-- Inspect person bounding boxes.
SELECT FRAME_ID, FRAME_NUMBER, CLASS_NAME, CONFIDENCE,
       BBOX_X1, BBOX_Y1, BBOX_X2, BBOX_Y2
FROM <installed_app_name>.APP_DATA.DETECTION_TABLE
WHERE VIDEO_ID = '<video_id>'
ORDER BY FRAME_NUMBER, CONFIDENCE DESC;
```

**Important:** `PROCESS_VIDEO` requires exactly one `UPLOADED` inventory record for the video ID. `RUN_YOLO_INFERENCE` requires exactly one `FRAMES_READY` record. Calling them out of order returns an error. The app's UI generates the ID during registration; it is not an arbitrary file name. Do not manually insert an inventory row unless you understand the app's path and status validation.

## Application privileges and security

`setup.sql` creates the application role `APP_USER` and grants it:

- `USAGE` on schemas `APP_DATA` and `APP_CODE`.
- `READ, WRITE` on `APP_DATA.VIDEO_STAGE`.
- `USAGE` on `APP_CODE.PROCESS_VIDEO(VARCHAR)` and `APP_CODE.RUN_YOLO_INFERENCE(VARCHAR)`.
- `SELECT` on `APP_DATA.VIDEO_TABLE`, `APP_DATA.FRAME_TABLE`, and `APP_DATA.DETECTION_TABLE`.
- `USAGE` on `APP_CODE.RETAILSIGHT_UI`.

The stored procedures are defined with `EXECUTE AS OWNER` and access app-owned objects. The provided `manifest.yml` declares no consumer table references or account-level privileges. The app does not request Snowflake credentials or an external PyPI access integration in the provided setup. `setup.sql` contains cleanup logic for an older external-access specification, which is not a new consumer setup requirement.

The app stores video files, sampled frame images, and detection results within the installed application's Snowflake objects. Treat uploaded videos as potentially sensitive content and apply your organization's data retention, access control, and privacy requirements. No automated deletion or retention policy is implemented in the supplied code.

## Troubleshooting

| Symptom | Suggested check |
| --- | --- |
| App cannot be opened | Verify installation, `APP_USER` grant, Streamlit access, and warehouse selection. |
| Upload fails | Verify MP4 format, UI size limit, stage access and warehouse/runtime permissions. Use the staged-file registration option if a valid MP4 is already present. |
| No staged files appear | Verify the MP4 is in the application's `APP_DATA.VIDEO_STAGE` and its name ends in `.mp4`. |
| Frame extraction fails | Check for an empty/corrupt video, unsupported codec, missing video stream or invalid frame rate. |
| Inference fails | Check the packaged ONNX model, runtime package availability, and video status `FRAMES_READY`. |
| Dashboard has zero detections | The model may not have found any people above the configured confidence threshold. |
| Annotated preview unavailable | Check that frames have `FRAME_IMAGE` bytes and the video status is `COMPLETED`. |
| Pipeline stays at intermediate status | Review procedure error details and application event logs; manual recovery may be needed. |

## Functional review: end-to-end consumer test

Use an account separate from the provider's development account to validate the **published listing version**:

1. Install RetailSight AI through Marketplace and grant `APP_USER` to a test role.
2. Open `APP_CODE.RETAILSIGHT_UI` without local Python, credentials, or provider data references.
3. Upload a new, consumer-owned MP4 featuring visible people, or register a consumer-staged MP4.
4. Run **Analyze Video (Detection Stage)** and verify transition from `UPLOADED` to `FRAMES_READY` to `COMPLETED`.
5. Confirm frames are present in `FRAME_TABLE` and detections for the same `VIDEO_ID` are present in `DETECTION_TABLE` (assuming visible people are detected).
6. Confirm original-video playback, annotated GIF, KPI cards, charts, frame explorer, and CSV download.
7. Repeat with a different consumer-owned video and verify that results are specific to that video rather than a fixed sample.
8. Record the tested listing name, published version/patch, region, warehouse, input format/size, elapsed processing time, and any errors for Marketplace Operations.

**Release gate:** The supplied code and screenshot establish the intended interface and implementation, but they are not evidence of a successful fresh consumer-account end-to-end run. Complete the above test before asserting Marketplace readiness.

## Known implementation boundaries

- The `manifest.yml` identifies **V1 / RetailSight V1**. The final Marketplace listing release directive and patch number must be checked separately; this README does not invent a patch number.
- The app is **person detection and frame-level analytics**, not a dwell-time or multi-camera tracking product.
- Frame extraction samples approximately one frame per second; the GIF preview is capped at 120 sampled images and resized to a maximum width of 640 pixels.
- The current UI does not bind consumer camera/zone metadata, expose a detection-table reference, or analyze external consumer tables. Its consumer-data path is **MP4 upload/staging**.
- The code has no application-level video deletion or reprocessing control for completed videos.
- The supplied SQL does not define a `DWELL_CATEGORY` function or `CV_DETECTIONS` view; neither is part of this version's documented API.

## Official Snowflake documentation

- [Snowflake Marketplace Native App listing standards](https://docs.snowflake.com/en/collaboration/guidelines-reqs-for-listing-apps)
- [Snowflake Native App Framework overview](https://docs.snowflake.com/developer-guide/native-apps/native-apps-about)
- [Installing and testing an application](https://docs.snowflake.com/developer-guide/native-apps/installing-testing-application)
- [Adding Streamlit to a Native App](https://docs.snowflake.com/developer-guide/native-apps/adding-streamlit)
- [Native App manifest reference](https://docs.snowflake.com/developer-guide/native-apps/manifest-reference)

---

**Provider:** LTM  
**Product:** RetailSight AI  
**Documentation scope:** Supplied `manifest.yml`, `setup.sql`, `environment.yml`, `proc.py`, `udf.py`, and `retailsight_app.py`.
