# Design Document - Safe-Trans AI

## System Architecture

### High-Level Overview

The Safe-Trans AI system follows a three-tier architecture with real-time communication:

```
[Bus Client] --HTTP POST--> [Cloud Processor] --WebSocket--> [RTO Dashboard]
     |                           |                              |
     |                           |                              |
   Python                    FastAPI                        React
  Script                     Server                         Web App
     |                           |                              |
     |                           |                              |
     +------ Image + GPS --------> AI Processing ---------> Live Map
             + Bus ID              YOLOv11                   Leaflet
                                   Heatmap                   Markers
                                      |
                                      v
                                 [Supabase DB]
```

### Component Flow

1. **Data Collection**: Python client on buses captures images with GPS coordinates and Bus ID
2. **Cloud Processing**: FastAPI server receives data, processes with YOLOv11, generates heatmaps
3. **Privacy Protection**: Faces are detected and blurred before storage
4. **Real-time Updates**: WebSocket broadcasts bus status to dashboard
5. **Visualization**: React dashboard displays live map with color-coded markers
6. **Data Persistence**: Supabase stores processed data and incident logs

## Folder Structure

### Backend (FastAPI)
```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI application entry point
│   ├── config.py               # Configuration settings
│   ├── dependencies.py         # Dependency injection
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes/
│   │   │   ├── __init__.py
│   │   │   ├── telemetry.py    # /upload-telemetry endpoint
│   │   │   ├── buses.py        # Bus status endpoints
│   │   │   └── incidents.py    # Incident management endpoints
│   │   └── websocket.py        # WebSocket connection handler
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── ai/
│   │   │   ├── __init__.py
│   │   │   ├── yolo_detector.py    # YOLOv11 person/face detection
│   │   │   ├── yolo_pose.py        # YOLOv11-Pose for standing detection
│   │   │   ├── face_blurrer.py     # Gaussian blur for privacy
│   │   │   ├── area_masking.py     # Footboard and aisle area definition
│   │   │   ├── occupancy_analyzer.py # Pixel occupancy and overlap analysis
│   │   │   ├── danger_zone_detector.py # People in danger zones detection
│   │   │   ├── heatmap_generator.py # Gaussian heatmap creation
│   │   │   └── crowd_analyzer.py   # Advanced overcrowding determination
│   │   ├── database/
│   │   │   ├── __init__.py
│   │   │   ├── connection.py       # Supabase connection
│   │   │   ├── models.py          # Database models
│   │   │   └── operations.py      # CRUD operations
│   │   └── utils/
│   │       ├── __init__.py
│   │       ├── image_processing.py # Image utilities
│   │       ├── validation.py      # Input validation
│   │       └── logging.py         # Logging configuration
│   │
│   └── schemas/
│       ├── __init__.py
│       ├── telemetry.py        # Pydantic models for telemetry
│       ├── bus.py              # Bus-related schemas
│       └── incident.py         # Incident schemas
│
├── tests/
│   ├── __init__.py
│   ├── test_api/
│   ├── test_ai/
│   └── test_database/
│
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

### Frontend (React)
```
frontend/
├── public/
│   ├── index.html
│   └── favicon.ico
│
├── src/
│   ├── components/
│   │   ├── Map/
│   │   │   ├── MapContainer.jsx    # Main map component
│   │   │   ├── BusMarker.jsx       # Individual bus markers
│   │   │   ├── MarkerCluster.jsx   # Clustering for nearby buses
│   │   │   └── MapControls.jsx     # Zoom/pan controls
│   │   │
│   │   ├── Dashboard/
│   │   │   ├── Dashboard.jsx       # Main dashboard layout
│   │   │   ├── StatusPanel.jsx     # Bus status overview
│   │   │   ├── AlertPanel.jsx      # Overcrowding alerts
│   │   │   └── FilterControls.jsx  # Date/location filters
│   │   │
│   │   ├── BusDetails/
│   │   │   ├── BusPopup.jsx        # Marker click popup
│   │   │   ├── ImageViewer.jsx     # Blurred image display
│   │   │   ├── HeatmapViewer.jsx   # Heatmap visualization
│   │   │   └── BusInfo.jsx         # Bus metadata display
│   │   │
│   │   └── Common/
│   │       ├── LoadingSpinner.jsx
│   │       ├── ErrorBoundary.jsx
│   │       └── Header.jsx
│   │
│   ├── hooks/
│   │   ├── useWebSocket.js         # WebSocket connection hook
│   │   ├── useMapData.js           # Map data management
│   │   └── useBusStatus.js         # Bus status tracking
│   │
│   ├── services/
│   │   ├── api.js                  # API client
│   │   ├── websocket.js            # WebSocket service
│   │   └── mapService.js           # Leaflet map utilities
│   │
│   ├── utils/
│   │   ├── constants.js            # App constants
│   │   ├── helpers.js              # Utility functions
│   │   └── validation.js           # Client-side validation
│   │
│   ├── styles/
│   │   ├── globals.css
│   │   ├── components/
│   │   └── themes/
│   │
│   ├── App.jsx
│   ├── index.js
│   └── setupTests.js
│
├── package.json
├── Dockerfile
└── nginx.conf
```

## API Specification

### REST Endpoints

#### POST /upload-telemetry
**Purpose**: Receive bus telemetry data with image for processing

**Request Format**:
```json
{
  "bus_id": "string",
  "latitude": "float",
  "longitude": "float",
  "timestamp": "ISO 8601 datetime",
  "image": "base64 encoded image data"
}
```

**Response Format**:
```json
{
  "status": "success|error",
  "message": "string",
  "data": {
    "telemetry_id": "uuid",
    "danger_zone_area_coverage": "float",
    "aisle_pixel_occupancy": "float", 
    "bounding_box_overlap_ratio": "float",
    "crowd_status": "safe|moderate_risk|high_risk",
    "area_risk_score": "float",
    "processing_time": "float"
  }
}
```

**Error Responses**:
- 400: Invalid request data
- 413: Image too large
- 429: Rate limit exceeded
- 500: Processing error

#### GET /buses/status
**Purpose**: Retrieve current status of all buses

**Response Format**:
```json
{
  "buses": [
    {
      "bus_id": "string",
      "latitude": "float",
      "longitude": "float",
      "last_update": "ISO 8601 datetime",
      "danger_zone_area_coverage": "float",
      "aisle_pixel_occupancy": "float",
      "bounding_box_overlap_ratio": "float",
      "crowd_status": "safe|moderate_risk|high_risk",
      "area_risk_score": "float"
    }
  ]
}
```

#### GET /buses/{bus_id}/history
**Purpose**: Retrieve historical data for specific bus

**Query Parameters**:
- `start_date`: ISO 8601 datetime
- `end_date`: ISO 8601 datetime
- `limit`: integer (default: 100)

### WebSocket Events

#### Connection Endpoint
```
ws://localhost:8000/ws
```

#### Event Types

**bus_status_update**:
```json
{
  "event": "bus_status_update",
  "data": {
    "bus_id": "string",
    "latitude": "float",
    "longitude": "float",
    "timestamp": "ISO 8601 datetime",
    "danger_zone_area_coverage": "float",
    "aisle_pixel_occupancy": "float",
    "bounding_box_overlap_ratio": "float",
    "crowd_status": "safe|moderate_risk|high_risk",
    "area_risk_score": "float",
    "heatmap_url": "string",
    "area_mask_url": "string"
  }
}
```

**incident_alert**:
```json
{
  "event": "incident_alert",
  "data": {
    "incident_id": "uuid",
    "bus_id": "string",
    "incident_type": "danger_zone_area_coverage|aisle_overcrowding|collision_detection",
    "severity": "high|medium|low",
    "danger_zone_area_coverage": "float",
    "aisle_pixel_occupancy": "float",
    "bounding_box_overlap_ratio": "float",
    "area_risk_score": "float",
    "message": "string",
    "timestamp": "ISO 8601 datetime"
  }
}
```

**connection_status**:
```json
{
  "event": "connection_status",
  "data": {
    "status": "connected|disconnected",
    "client_count": "integer"
  }
}
```

## AI Workflow

### Processing Pipeline

```
1. Image Input
   ↓
2. YOLOv11 Face Detection (confidence > 0.5)
   ↓
3. Gaussian Blur Application to Face Regions
   ↓
4. YOLOv11 Person Detection (confidence > 0.5)
   ↓
5. YOLOv11-Pose Detection for Standing Passengers
   ↓
6. Area Masking (Footboard & Aisle Definition)
   ↓
7. Danger Zone Analysis (People on Footboard)
   ↓
8. Pixel Occupancy Analysis (Aisle Density)
   ↓
9. Gaussian Heatmap Generation
   ↓
10. Advanced Crowd Status Determination
   ↓
11. Save Blurred Image & Metadata
   ↓
12. Delete Original Image from Memory
   ↓
13. WebSocket Broadcast
```

### Detailed Workflow Steps

#### Step 1: Image Input Validation
- Validate image format (JPEG, PNG)
- Check image size limits (max 10MB)
- Verify GPS coordinates are valid

#### Step 2: Face Detection
- Load YOLOv11 model for face detection
- Process image with confidence threshold 0.5
- Extract face bounding boxes

#### Step 3: Privacy Protection
- Apply Gaussian blur (kernel size: 15x15, sigma: 10)
- Blur all detected face regions
- Ensure complete face coverage

#### Step 4: Person Detection
- Use YOLOv11 person detection model
- Process original image (before blurring)
- Extract person bounding boxes with confidence > 0.5

#### Step 5: Pose Detection
- Apply YOLOv11-Pose model to detect keypoints
- Identify standing passengers based on pose analysis
- Extract pose confidence scores and keypoint positions

#### Step 6: Area Masking
- Define footboard danger zones using predefined masks
- Define aisle areas for density analysis
- Apply masks to segment bus interior regions

#### Step 7: Danger Zone Analysis
- Apply footboard area masks to detected person bounding boxes
- Calculate area coverage percentage within danger zones
- Identify bounding boxes that intersect with danger zone polygons

#### Step 8: Collision Detection Analysis
- Calculate Intersection over Union (IoU) for all person bounding boxes
- Identify overlapping bounding boxes indicating overcrowding
- Weight collision severity based on location (danger zones vs. aisles)

#### Step 9: Pixel Occupancy Analysis
- Apply aisle area masks to the image
- Calculate pixel occupancy within aisle regions using bounding box coverage
- Measure aisle density using area coverage ratios

#### Step 10: Heatmap Generation
- Create Gaussian heatmap using person bounding box centers
- Weight heatmap based on danger zone proximity and collision density
- Apply higher intensities for overlapping bounding boxes
- Normalize intensity values to 0-255 range
- Generate heatmap overlay image

#### Step 11: Area-Based Crowd Status Determination
- Evaluate danger zone area coverage levels
- Assess aisle pixel occupancy metrics
- Analyze bounding box collision ratios
- Apply multi-factor risk assessment based on area masking
- Determine crowd status using area-based thresholds

#### Step 12: Data Storage
- Store blurred image in Supabase storage
- Save telemetry record with area-based metrics
- Log incident if danger zone coverage or collision ratios exceed thresholds
- Permanently delete original image

#### Step 13: Real-time Broadcasting
- Broadcast bus status via WebSocket
- Include heatmap URL and crowd status
- Trigger dashboard updates

### Advanced Crowd Status Determination

**Pure Area-Based Risk Assessment**:

#### Footboard Danger Zone Analysis
- **Area Coverage**: Calculate percentage of danger zone polygons covered by person bounding boxes
- **Collision Detection**: Measure bounding box overlap ratios within danger zones
- **Risk Thresholds**:
  - **Safe**: Danger zone coverage < 15% AND overlap ratio < 20%
  - **Moderate Risk**: Danger zone coverage 15-35% OR overlap ratio 20-40%
  - **High Risk**: Danger zone coverage > 35% OR overlap ratio > 40%

#### Aisle Density Analysis
- **Pixel Occupancy**: Calculate percentage of aisle mask pixels covered by person bounding boxes
- **Overlap Detection**: Measure bounding box intersection ratios within aisle areas
- **Density Thresholds**:
  - **Safe**: Aisle pixel occupancy < 65% AND overlap ratio < 25%
  - **Moderate Risk**: Aisle pixel occupancy 65-85% OR overlap ratio 25-45%
  - **High Risk**: Aisle pixel occupancy > 85% OR overlap ratio > 45%

#### Collision Detection Algorithm
- **IoU Calculation**: Compute Intersection over Union for all person bounding boxes
- **Zone-Weighted Overlaps**: Danger zone collisions weighted 3x higher than aisle collisions
- **Spatial Clustering**: Group overlapping bounding boxes to identify congestion hotspots

#### Final Risk Determination
- **Priority Logic**: Danger zone violations always override aisle assessments
- **Collision Override**: High overlap ratios (>40%) in any area trigger immediate high-risk status
- **Temporal Smoothing**: Apply 3-frame moving average to prevent status flickering
- **No Count Dependencies**: Status determined purely by spatial occupancy and collision analysis

## Database Schema

### Supabase Tables

#### buses
```sql
CREATE TABLE buses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bus_id VARCHAR(50) UNIQUE NOT NULL,
    route_name VARCHAR(100),
    capacity INTEGER DEFAULT 50,
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### telemetry_logs
```sql
CREATE TABLE telemetry_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bus_id VARCHAR(50) NOT NULL REFERENCES buses(bus_id),
    latitude DECIMAL(10, 8) NOT NULL,
    longitude DECIMAL(11, 8) NOT NULL,
    
    -- Area-based occupancy metrics
    danger_zone_area_coverage DECIMAL(5, 2) NOT NULL, -- Percentage of danger zone area covered
    aisle_pixel_occupancy DECIMAL(5, 2) NOT NULL, -- Percentage of aisle pixels occupied
    bounding_box_overlap_ratio DECIMAL(5, 2) NOT NULL, -- Collision detection ratio
    
    -- Area masking data
    total_danger_zone_area INTEGER NOT NULL, -- Total pixels in danger zones
    occupied_danger_zone_area INTEGER NOT NULL, -- Occupied pixels in danger zones
    total_aisle_area INTEGER NOT NULL, -- Total aisle area pixels
    occupied_aisle_area INTEGER NOT NULL, -- Occupied aisle area pixels
    
    -- Collision detection metrics
    total_bounding_boxes INTEGER NOT NULL,
    overlapping_bounding_boxes INTEGER NOT NULL,
    max_overlap_iou DECIMAL(5, 3), -- Highest IoU detected
    
    -- Risk assessment
    crowd_status VARCHAR(20) NOT NULL, -- safe, moderate_risk, high_risk
    area_risk_score DECIMAL(5, 2) NOT NULL, -- 0-100 area-based risk score
    
    -- Pose detection metrics (for standing detection only)
    pose_detection_confidence DECIMAL(5, 3),
    standing_passengers_detected INTEGER,
    
    -- Storage URLs
    image_url TEXT,
    heatmap_url TEXT,
    area_mask_url TEXT,
    
    processing_time DECIMAL(5, 3),
    timestamp TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### incidents
```sql
CREATE TABLE incidents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bus_id VARCHAR(50) NOT NULL REFERENCES buses(bus_id),
    telemetry_log_id UUID REFERENCES telemetry_logs(id),
    severity VARCHAR(20) NOT NULL,
    incident_type VARCHAR(50) DEFAULT 'overcrowding',
    description TEXT,
    resolved BOOLEAN DEFAULT FALSE,
    resolved_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Indexes for Performance

```sql
-- Optimize telemetry queries
CREATE INDEX idx_telemetry_bus_timestamp ON telemetry_logs(bus_id, timestamp DESC);
CREATE INDEX idx_telemetry_location ON telemetry_logs(latitude, longitude);
CREATE INDEX idx_telemetry_crowd_status ON telemetry_logs(crowd_status, timestamp DESC);

-- Optimize incident queries
CREATE INDEX idx_incidents_bus_unresolved ON incidents(bus_id, resolved, created_at DESC);
CREATE INDEX idx_incidents_severity ON incidents(severity, created_at DESC);
```

### Row Level Security (RLS)

```sql
-- Enable RLS on all tables
ALTER TABLE buses ENABLE ROW LEVEL SECURITY;
ALTER TABLE telemetry_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE incidents ENABLE ROW LEVEL SECURITY;

-- Create policies for authenticated users
CREATE POLICY "Allow authenticated read access" ON buses
    FOR SELECT USING (auth.role() = 'authenticated');

CREATE POLICY "Allow authenticated read access" ON telemetry_logs
    FOR SELECT USING (auth.role() = 'authenticated');

CREATE POLICY "Allow authenticated read access" ON incidents
    FOR SELECT USING (auth.role() = 'authenticated');
```

## Area Masking and Pose Detection

### Area Masking Implementation

#### Footboard Danger Zones
- **Definition**: Areas near bus doors and steps where passengers are at risk
- **Mask Creation**: Predefined polygon masks for each camera angle
- **Dynamic Adjustment**: Masks can be calibrated per bus model/camera setup
- **Risk Assessment**: Any person detected within these zones triggers high-risk status

#### Aisle Areas
- **Definition**: Central walkway and standing areas within the bus
- **Pixel Occupancy**: Calculate percentage of aisle pixels occupied by people
- **Density Thresholds**: 
  - < 60%: Normal density
  - 60-80%: Moderate density
  - > 80%: High density (overcrowded)

#### Mask Configuration Format
```json
{
  "bus_model": "standard_city_bus",
  "camera_position": "rear_interior",
  "danger_zones": [
    {
      "name": "front_door",
      "polygon": [[x1, y1], [x2, y2], [x3, y3], [x4, y4]],
      "risk_weight": 1.0
    },
    {
      "name": "rear_door", 
      "polygon": [[x1, y1], [x2, y2], [x3, y3], [x4, y4]],
      "risk_weight": 1.0
    }
  ],
  "aisle_areas": [
    {
      "name": "main_aisle",
      "polygon": [[x1, y1], [x2, y2], [x3, y3], [x4, y4]]
    }
  ]
}
```

### YOLOv11-Pose Integration

#### Pose Detection Pipeline
1. **Keypoint Detection**: Extract 17 COCO keypoints per person
2. **Standing Classification**: Analyze pose to determine if person is standing
3. **Confidence Filtering**: Only use poses with confidence > 0.6
4. **Pose Validation**: Verify pose consistency and anatomical correctness

#### Standing Detection Logic
```python
def is_standing(keypoints, confidence_threshold=0.6):
    """
    Determine if person is standing based on pose keypoints
    """
    # Key points: nose, shoulders, hips, knees, ankles
    required_points = ['nose', 'left_shoulder', 'right_shoulder', 
                      'left_hip', 'right_hip', 'left_knee', 'right_knee']
    
    # Check if person is upright (shoulders above hips)
    shoulder_y = (keypoints['left_shoulder'][1] + keypoints['right_shoulder'][1]) / 2
    hip_y = (keypoints['left_hip'][1] + keypoints['right_hip'][1]) / 2
    
    # Standing if shoulders significantly above hips
    is_upright = shoulder_y < hip_y - 20  # pixel threshold
    
    # Additional checks for pose confidence and completeness
    pose_confidence = calculate_pose_confidence(keypoints)
    
    return is_upright and pose_confidence > confidence_threshold
```

#### Pose-Based Risk Assessment
- **Standing in Danger Zones**: Highest risk factor
- **Standing in Aisles**: Moderate risk, depends on density
- **Seated Passengers**: Lower risk weight in calculations
- **Pose Confidence**: Used to weight the reliability of standing detection

## Technology Stack

### Backend
- **Framework**: FastAPI 0.104+
- **AI/ML**: YOLOv11 + YOLOv11-Pose (Ultralytics), OpenCV, NumPy
- **Image Processing**: Pillow, scikit-image, OpenCV for area masking
- **Database**: Supabase (PostgreSQL)
- **WebSocket**: FastAPI WebSocket support
- **Deployment**: Docker, Uvicorn

### Frontend
- **Framework**: React 18+
- **Mapping**: Leaflet with React-Leaflet
- **State Management**: React Context + useReducer
- **WebSocket**: Native WebSocket API
- **Styling**: CSS Modules + Tailwind CSS
- **Build Tool**: Vite
- **Deployment**: Nginx, Docker

### Infrastructure
- **Cloud Platform**: Supabase (Database + Storage)
- **Container Orchestration**: Docker Compose
- **Monitoring**: Built-in logging + error tracking
- **CI/CD**: GitHub Actions (future enhancement)

## Security Considerations

### Privacy Protection
- Immediate face blurring before storage
- No mechanism to access original facial data
- Secure deletion of unblurred images
- GDPR compliance for data handling

### API Security
- Rate limiting on all endpoints
- Input validation and sanitization
- CORS configuration for frontend
- Authentication for sensitive operations

### Data Security
- Encrypted data transmission (HTTPS/WSS)
- Supabase RLS for data access control
- Secure image storage with access controls
- Regular security audits and updates

## Performance Requirements

### Scalability Targets
- Support 100 concurrent bus connections
- Process images within 15 seconds
- Handle 1000+ WebSocket connections
- Store 10,000+ telemetry records daily

### Optimization Strategies
- Image compression before processing
- Efficient YOLOv11 model inference
- Database query optimization
- WebSocket connection pooling
- Caching for frequently accessed data

This design provides a comprehensive foundation for implementing the Safe-Trans AI system while ensuring privacy, performance, and scalability requirements are met.