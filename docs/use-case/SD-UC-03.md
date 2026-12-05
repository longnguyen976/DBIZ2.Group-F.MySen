# Sequence Diagram: SD-UC-03 Interactive Map & Navigation

Analysis level: how the parts of MySen talk to each other when a visitor opens the interactive park map, sees their position, searches for an attraction, gets walking directions and sees live wait times, and when operations staff update a wait time or status. The visitor's choices are shown in the activity diagram [AD-UC-03](../activity/AD-UC-03.md). The screen is [S-F03-01](../external-design/screens/screen-spec-S-F03-01.md).

| Field | Value |
| --- | --- |
| Use case | UC-03 Interactive Map & Navigation |
| Version | v1.0 |
| FRs | FR-03-01 to FR-03-06 |
| Owner | Nguyễn Thị Phúc An |

## Diagram

### SEQ-UC03-A: Open Map and Show Current Position

**FRs:** FR-03-01, FR-03-02

```mermaid
sequenceDiagram
  actor Visitor as Park Visitor
  participant App as MySen Mobile App
  participant Map as Map & POI Service
  participant DB as MySen Database
  participant SDK as Map SDK & GPS Service

  Visitor->>App: A01 Open interactive map (S-F03-01)
  App->>Map: A02 Request map layers and POI list
  Map->>DB: A03 Read park map layers and POI metadata
  DB-->>Map: A04 Return layers and POIs
  Map-->>App: A05 Return map data
  App->>SDK: A06 Render 2.5D/3D map with POI markers
  SDK-->>Visitor: A07 Show map with POI markers
  App->>Visitor: A08 Request location permission

  alt Permission granted
    Visitor-->>App: A09 Allow location
    loop While the map screen is open
      App->>SDK: A10 Read GPS / Beacon coordinates
      SDK-->>App: A11 Return coordinates
      App-->>Visitor: A12 Update "You are here" marker
    end
  else Permission denied
    Visitor-->>App: A13 Deny location
    App-->>Visitor: A14 Show map without position marker and show notice
  end
```

### SEQ-UC03-B: Search Attraction or POI

**FRs:** FR-03-03

```mermaid
sequenceDiagram
  actor Visitor as Park Visitor
  participant App as MySen Mobile App
  participant Map as Map & POI Service
  participant DB as MySen Database

  Visitor->>App: B01 Enter attraction name and tap Search
  App->>Map: B02 Search POI / attraction by name
  Map->>DB: B03 Query POI, status and wait time
  DB-->>Map: B04 Return query result

  alt Data unavailable or system error
    Map-->>App: B05 Return error
    App-->>Visitor: B06 Show error message and Try Again
  else No match
    Map-->>App: B07 Return similar names
    App-->>Visitor: B08 Show not-found message and similar names
  else Match, attraction Closed
    Map-->>App: B09 Return attraction with status Closed
    App-->>Visitor: B10 Show "currently closed" message, no route offered
  else Match, attraction Open
    Map-->>App: B11 Return location, status, wait time
    App-->>Visitor: B12 Show location, Open status, wait time and walking time
  end
```

### SEQ-UC03-C: Walking Directions

**FRs:** FR-03-04

```mermaid
sequenceDiagram
  actor Visitor as Park Visitor
  participant App as MySen Mobile App
  participant SDK as Map SDK & GPS Service

  Visitor->>App: C01 Select Open attraction and tap Get Directions
  App->>SDK: C02 Request pedestrian route from current position
  Note over SDK: Routing runs on the device. No backend call.
  SDK-->>App: C03 Return route path, walking time and distance
  App-->>Visitor: C04 Show route line, walking time and distance
```

### SEQ-UC03-D: Refresh Wait Time and Status

**FRs:** FR-03-05

```mermaid
sequenceDiagram
  actor Visitor as Park Visitor
  participant App as MySen Mobile App
  participant Map as Map & POI Service
  participant DB as MySen Database

  Visitor->>App: D01 Open attraction details
  loop Periodic refresh while the details are open
    App->>Map: D02 Request latest wait time and status
    Map->>DB: D03 Read attraction wait time and status
    DB-->>Map: D04 Return stored values
    Map-->>App: D05 Return latest values

    alt Status Open
      App-->>Visitor: D06 Show wait time and Open status
    else Status Closed
      App-->>Visitor: D07 Show Closed status instead of wait time
    end
  end
```

### SEQ-UC03-E: Staff Update of Wait Time and Status

**FRs:** FR-03-06

```mermaid
sequenceDiagram
  actor Staff as Staff & Admin
  participant Admin as Admin Interface
  participant Map as Map & POI Service
  participant DB as MySen Database

  Staff->>Admin: E01 Submit new wait time and Open / Closed status
  Admin->>Map: E02 Send update
  Map->>Map: E03 Check staff authorisation and validate allowed fields
  Map->>DB: E04 Save wait time and status
  DB-->>Map: E05 Confirm saved
  Map-->>Admin: E06 Return confirmation
  Admin-->>Staff: E07 Show update confirmed
  Note over DB: Visitors see the new values at their next read (SEQ-UC03-B, SEQ-UC03-D).
```

## Notes

* **Lifelines:** "Map & POI Service" and "MySen Database" come from [architecture.md](../architecture/adr/architecture.md). "Map SDK & GPS Service" is the external entity in [context-diagram.md](../context/context-diagram.md). "Operations Staff" is shown as "Staff & Admin", the lane name used in AD-UC-03.
* **Routing on the device:** the walking route, time and distance are calculated by the Map SDK on the phone (FR-03-04). Walking time and wait time are separate values and are never added together.
* **Staff update and visitors:** SEQ-UC03-E and the visitor diagrams are not connected by a message. They share only the stored values in the database, so a visitor sees an update at the next read, not instantly (AD-UC-03 reading notes).
* **Alt fragments:** `alt` in SEQ-UC03-B matches decision `d2` in AD-UC-03, and `alt` in SEQ-UC03-D matches `d4`. The permission `alt` in SEQ-UC03-A matches `d1`.
* **Open points:** refresh intervals for position and wait time are not defined in FR-03-02 and FR-03-05 (see AD-UC-03 section 6 #3). What the visitor sees when no position is available for directions is not defined (AD-UC-03 section 6 #4).
