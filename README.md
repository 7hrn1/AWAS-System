# Automated Awareness Safety System (AWAS)

## Project Overview
The **Automated Awareness Safety System (AWAS)** is a Big Data streaming application designed to enhance road safety in Malaysia. It implements a point-to-point average-speed enforcement mechanism to identify vehicles exceeding legal speed limits between two distinct checkpoints. 

Traditional point-capture cameras are often bypassed by drivers who slow down near the camera and accelerate thereafter. AWAS addresses this by logging timestamps at **Point A** and **Point B**, calculating the travel time over a known distance, and deriving the average speed. If the average speed exceeds the limit (e.g., 110 km/h on expressways), a violation is flagged.

## Architecture
The project leverages a modern Big Data stack:
- **Apache Kafka**: Handles real-time data ingestion through multiple producers simulating camera events.
- **Apache Spark Structured Streaming**: Performs stateful stream-stream joins to match vehicle license plates across different cameras and calculates speeds in near real-time.
- **MongoDB**: Serves as the primary scalable storage for raw events, static metadata (vehicles and cameras), and processed violation records.
- **Python 3**: The core language for development and simulation.

## Project Structure
The project is organized into several Jupyter Notebooks:
- **`data_design_streaming.ipynb`**: The main notebook containing data preprocessing, segment threshold calculations, and the Spark Structured Streaming application logic.
- **`producer_a.ipynb`**, **`producer_b.ipynb`**, **`producer_c.ipynb`**: Kafka producers simulating real-time events from three different camera locations (A, B, and C).
- **`visualisation.ipynb`**: Contains interactive dashboards, line graphs, and map-based visualizations to monitor violations and traffic patterns.

## Prerequisites
To run this project, ensure you have the following installed:
- **Docker**: For running Kafka and MongoDB.
- **Python 3.8+**
- **Python Libraries**: 
  - `pyspark`
  - `kafka3` (or `confluent-kafka`)
  - `pymongo`
  - `pandas`
  - `matplotlib`
  - `folium`
  - `ipywidgets`

## How to Run and Check

### 1. Environment Setup
- Ensure your Spark and Kafka environment is configured. 
- Start MongoDB and Kafka instances (e.g., via Docker). 
- Update the `hostip` in each notebook to match your local or container IP address.

### 2. Data Initialisation
Navigate to **`data_design_streaming.ipynb`** and run the following sections:
- **Part 0: Data Preprocessing**: Loads `vehicle.csv`, `camera.csv`, and `camera_event_historic.csv` into MongoDB.
- **Compute and Store Thresholds**: Calculates minimum legal travel times between camera segments.

### 3. Start Streaming
To simulate real-time traffic:
- Open and run **`producer_a.ipynb`**, **`producer_b.ipynb`**, and **`producer_c.ipynb`**. These will start feeding data into the `awas_cam_events` Kafka topic every 5 seconds.
- Run the **Streaming Application** cells in **`data_design_streaming.ipynb`**. Spark will begin processing the live stream, joining records, and detecting violations.

### 4. Verification
- **Console Output**: Non-violation events will be printed to the Spark console.
- **MongoDB**: Using a tool like MongoDB Compass or the shell, check the `violations` collection in the `awas_system` database for new records.
- **Visualization**: Open **`visualisation.ipynb`** and run the cells to view:
  - Real-time line graphs of violation counts and speeds.
  - An interactive map showing violation hotspots.

## Implementation Details
- **Join Strategy**: Spark joins events based on `car_plate`, ensures correct time order (`timestamp_b > timestamp_a`), and uses a batch offset to manage the matching window.
- **Violation Rules**: A vehicle is flagged if its instantaneous speed at a camera or its average speed over a segment exceeds the legal limit.
- **Idempotency**: The system uses MongoDB upserts keyed by a unique `violation_id` to prevent duplicate records in case of restarts or network issues.

---
*Developed for FIT3182: Big Data Management and Processing (2025)*
