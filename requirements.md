# Requirements Document

## Introduction

Safe-Trans AI is a cloud-based AI system designed to monitor bus overcrowding in real-time using computer vision and provide live updates to transportation authorities. The system combines computer vision, real-time communication, and interactive dashboards to help Regional Transport Offices (RTOs) monitor and manage bus capacity across their fleet.

## Glossary

- **Safe_Trans_AI_System**: The complete cloud-based monitoring system
- **Client_Component**: Python application running on buses for data collection
- **Cloud_Processor**: FastAPI server handling AI processing and API endpoints
- **Dashboard**: React-based web interface for RTO operators
- **Database**: Supabase database for persistent storage
- **YOLOv11_Detector**: AI model for person detection in images
- **Gaussian_Heatmap**: Visual representation of passenger density distribution
- **Bus_Status**: Classification of bus as crowded (red) or safe (green)
- **RTO_Operator**: Regional Transport Office staff using the dashboard
- **WebSocket_Channel**: Real-time communication channel for live updates

## Requirements

### Requirement 1: Real-time Bus Data Collection

**User Story:** As an RTO operator, I want buses to automatically collect and transmit image data with location information, so that I can monitor bus conditions in real-time.

#### Acceptance Criteria

1. WHEN a bus captures an image, THE Client_Component SHALL include GPS coordinates and Bus ID with the image data
2. WHEN image data is ready for transmission, THE Client_Component SHALL send it to the Cloud_Processor via HTTP POST
3. WHEN network connectivity is available, THE Client_Component SHALL transmit data within 30 seconds of capture
4. WHEN transmission fails, THE Client_Component SHALL retry transmission up to 3 times with exponential backoff
5. THE Client_Component SHALL validate GPS coordinates are within valid latitude/longitude ranges before transmission

### Requirement 2:Privacy-First AI Person Detection

**User Story:** As a citizen, I want my identity to be protected when my image is captured, so that my privacy is not compromised by the monitoring system.

#### Acceptance Criteria

1. WHEN a bus image is received, THE Cloud_Processor SHALL first identify all faces using the YOLOv11_Detector pipeline
2. THE Cloud_Processor SHALL apply a Gaussian Blur to every detected face region before the image is stored or visualized
3. THE Cloud_Processor SHALL perform person counting and density analysis on the original image in memory, but SHALL ONLY save the blurred version to the Database
4. THE Cloud_Processor SHALL ensure the unblurred source image is permanently deleted from the processing buffer immediately after blurring
5. THE YOLOv11_Detector SHALL maintain a detection confidence threshold of 0.5 for both face detection and person counting

### Requirement 3: Gaussian Heatmap Generation

**User Story:** As an RTO operator, I want to see visual heatmaps of passenger density, so that I can quickly identify crowded areas within buses.

#### Acceptance Criteria

1. WHEN person detection is complete, THE Cloud_Processor SHALL generate a Gaussian heatmap based on detected person positions
2. WHEN generating heatmaps, THE Cloud_Processor SHALL use detected bounding box centers as heat sources
3. WHEN multiple persons are detected in close proximity, THE Gaussian_Heatmap SHALL show increased intensity in those areas
4. THE Cloud_Processor SHALL normalize heatmap values to a 0-255 intensity range
5. THE Cloud_Processor SHALL return heatmap data in a format compatible with web display

### Requirement 4: Real-time Dashboard Updates

**User Story:** As an RTO operator, I want to see live updates of bus status on an interactive map, so that I can respond quickly to overcrowding situations.

#### Acceptance Criteria

1. WHEN bus data is processed, THE Cloud_Processor SHALL broadcast updates via WebSocket_Channel
2. WHEN receiving WebSocket updates, THE Dashboard SHALL update bus markers on the map within 2 seconds
3. WHEN a bus is determined to be crowded, THE Dashboard SHALL display a red marker at the bus location
4. WHEN a bus is determined to be safe, THE Dashboard SHALL display a green marker at the bus location
5. WHEN WebSocket connection is lost, THE Dashboard SHALL attempt to reconnect automatically

### Requirement 5: Interactive Map & Privacy-Compliant Visualization

**User Story:** As an RTO operator, I want to interact with a map showing all monitored buses and view overcrowding evidence without accessing private facial data.

#### Acceptance Criteria

1. THE Dashboard SHALL display an interactive map using the Leaflet library with real-time bus markers
2. WHEN an RTO_Operator clicks a bus marker, THE Dashboard SHALL show the most recent Anonymized (Blurred) Image and Heatmap
3. THE Dashboard SHALL NOT provide any mechanism or "unblur" feature to access original facial data
4. THE Dashboard SHALL support zooming and panning across the service area while maintaining privacy-compliant views
5. WHEN multiple buses are in close proximity, THE Dashboard SHALL use clustering to prevent marker overlap for better usability

### Requirement 6: Data Persistence and Retrieval

**User Story:** As an RTO operator, I want historical data to be stored and retrievable, so that I can analyze patterns and generate reports.

#### Acceptance Criteria

1. WHEN bus data is processed, THE Database SHALL store the image, GPS coordinates, Bus ID, timestamp, and person count
2. WHEN overcrowding is detected, THE Database SHALL log an incident record with severity level
3. WHEN queried for historical data, THE Database SHALL return records filtered by date range, Bus ID, or location
4. THE Database SHALL maintain data integrity and prevent duplicate entries for the same timestamp and Bus ID
5. THE Database SHALL support efficient queries for the most recent status of all buses

### Requirement 7: RESTful API Design

**User Story:** As a system integrator, I want well-defined API endpoints, so that I can integrate with the Safe-Trans AI system programmatically.

#### Acceptance Criteria

1. THE Cloud_Processor SHALL provide a POST endpoint for receiving bus image data
2. THE Cloud_Processor SHALL provide GET endpoints for retrieving bus status and historical data
3. WHEN API requests are malformed, THE Cloud_Processor SHALL return appropriate HTTP status codes and error messages
4. THE Cloud_Processor SHALL validate all input data and reject invalid requests with descriptive error messages
5. THE Cloud_Processor SHALL implement rate limiting to prevent abuse and ensure system stability

### Requirement 8: System Performance and Reliability

**User Story:** As an RTO operator, I want the system to be reliable and performant, so that I can depend on it for critical transportation monitoring.

#### Acceptance Criteria

1. THE Safe_Trans_AI_System SHALL handle concurrent requests from up to 100 buses simultaneously
2. WHEN system load is high, THE Cloud_Processor SHALL maintain response times under 15 seconds for image processing
3. WHEN database operations fail, THE Safe_Trans_AI_System SHALL implement retry logic with exponential backoff
4. THE Safe_Trans_AI_System SHALL maintain 99% uptime during operational hours
5. WHEN errors occur, THE Safe_Trans_AI_System SHALL log detailed error information for debugging and monitoring