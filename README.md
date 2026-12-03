# Create an Ontology with Fabric IQ

## Introduction

This lab demonstrates how to create a complete Fabric IQ ontology for a fictitious healthcare organization by manually defining entity types, properties, keys, relationships, and data bindings.

The sample dataset represents:

- Hospitals
- Departments
- Rooms
- Patients
- Vital sign monitoring equipment
- Vital sign readings

> [!IMPORTANT]
> Ontology in Microsoft Fabric is currently in preview.

**Estimated duration:** 40 minutes

> [!NOTE]
> Access to a Fabric paid capacity or Fabric trial is required, along with permissions to create items in a workspace.
>
> The following tenant settings must be enabled:
>
> - **Users can create ontology (preview) items**
> - **Users can create Fabric items**
>
> The exercise uses the new ontology experience and does not require graph materialization.

---

## General Evaluation

## Key Aspects

### Ontology Components

The ontology includes:

| Entity Type | Purpose |
|------------|---------|
| Hospital | Healthcare facilities |
| Department | Hospital departments |
| Room | Physical rooms |
| Patient | Admitted patients |
| VitalSignEquipment | Monitoring devices |

### Relationship Structure

```text
Hospital
  └── contains
      Department
        └── has
            Room

Patient
  └── assignedTo
      Room

VitalSignEquipment
  ├── monitors
  │     Patient
  └── locatedIn
        Room
```

### Data Sources

| Source | Purpose |
|----------|----------|
| Lakehouse | Static master/reference data |
| Eventhouse | Time-series vital sign readings |

---

## Architecture & Environment

### Prerequisites

- Microsoft Fabric capacity (paid or trial)
- Workspace creation permissions
- Ontology preview enabled
- Fabric item creation permissions

### Solution Components

| Component | Name |
|------------|---------|
| Workspace | User-defined |
| Lakehouse | `LamnaHealthcareLH` |
| Eventhouse | `LamnaHealthcareEH` |
| Ontology | `LamnaHealthcareOntology` |

### Data Assets

#### Lakehouse Tables

| Table |
|---------|
| hospitals |
| departments |
| rooms |
| patients |
| vitalsignequipment |

#### Eventhouse Table

| Table |
|---------|
| VitalSignsReadings |

---

## Workflow

### Activity 1: Create the Workspace

Creates the Fabric workspace used throughout the lab.

- [X] Open the Microsoft Fabric home page.
- [X] Sign in with Fabric credentials.
- [X] Select **Workspaces**.
- [ ] Create a new workspace.
- [ ] Under **Advanced**, select a Fabric capacity or **Fabric Trial**.
- [ ] Select **Apply**.
- [ ] Verify that the workspace is created and empty.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/c1868b1a-37e0-4937-a8f2-c0571c6a261a" />


---

### Activity 2: Create the Lakehouse

Creates the primary storage location for static healthcare data.

#### Sub-Activity: Create the Lakehouse

- [ ] Select **+ New item** > **Lakehouse**.
- [ ] Name the lakehouse `LamnaHealthcareLH`.
- [ ] Leave **Lakehouse schemas** enabled.
- [ ] Select **Create**.

#### Sub-Activity: Download Sample Data

Downloads source files used by the ontology.

- [ ] Download **sample-data.zip**.
- [ ] Extract the contents locally.

Available files:

| File | Description |
|---------|---------|
| Hospitals.csv | Healthcare facilities |
| Departments.csv | Hospital departments |
| Rooms.csv | Rooms within departments |
| Patients.csv | Patient assignments |
| VitalSignEquipment.csv | Monitoring equipment |
| VitalSignsReadings.csv | Vital sign readings |

> [!NOTE]
> `VitalSignsReadings.csv` is loaded later into the Eventhouse and not into the Lakehouse.

#### Sub-Activity: Upload Files

Loads source files into the Lakehouse.

- [ ] Select **Get data** > **Upload files**.
- [ ] Upload:
  - [ ] Hospitals.csv
  - [ ] Departments.csv
  - [ ] Rooms.csv
  - [ ] Patients.csv
  - [ ] VitalSignEquipment.csv
- [ ] Select **Upload**.
- [ ] Wait until all uploads complete.

#### Sub-Activity: Convert Files to Tables

Converts uploaded files into Lakehouse tables.

For each uploaded CSV file:

- [ ] Open **Files** in Lakehouse Explorer.
- [ ] Select the file ellipsis (**...**).
- [ ] Select **Load to Tables** > **New table**.
- [ ] Use the file name in lowercase as the table name.
- [ ] Enable **Use header for column names**.
- [ ] Keep the separator as comma (` , `).
- [ ] Select **Load**.
- [ ] Wait for completion before processing the next file.

Expected tables:

- [ ] hospitals
- [ ] departments
- [ ] rooms
- [ ] patients
- [ ] vitalsignequipment

---

### Activity 3: Create the Eventhouse

Creates storage for time-series monitoring data.

#### Sub-Activity: Create the Eventhouse

- [ ] Select **+ New item** > **Eventhouse**.
- [ ] Name the Eventhouse `LamnaHealthcareEH`.
- [ ] Select **Create**.
- [ ] Open the automatically created KQL database.

#### Sub-Activity: Load Vital Sign Data

Loads time-series readings into the KQL database.

- [ ] Select **Get data** > **Local file**.
- [ ] Create a new table named `VitalSignsReadings`.
- [ ] Upload `VitalSignsReadings.csv`.
- [ ] Select **Next**.
- [ ] Verify:
  - [ ] First row header enabled.
  - [ ] Six columns detected.
  - [ ] EquipmentId present.
  - [ ] Timestamp present.
- [ ] Select **Finish**.
- [ ] Wait for ingestion to complete.
- [ ] Verify the table contains **20 rows**.

Expected table:

```text
VitalSignsReadings
```

---

### Activity 4: Create the Ontology

Creates the ontology structure.

#### Sub-Activity: Create the Ontology Item

- [ ] Select **+ New item** > **Ontology (preview)**.
- [ ] Name the ontology `LamnaHealthcareOntology`.
- [ ] Select **Create**.
- [ ] Verify the ontology canvas opens.

---

### Activity 5: Create Entity Types

Defines ontology entities and keys.

#### Sub-Activity: Create Hospital Entity

Represents healthcare facilities.

Properties:

| Property | Type |
|-----------|--------|
| HospitalId | Integer |
| HospitalName | String |
| City | String |
| State | String |

Key:

```text
HospitalId
```

- [ ] Create entity type **Hospital**.
- [ ] Add all properties.
- [ ] Save properties.
- [ ] Define entity key as `HospitalId`.
- [ ] Save changes.

#### Sub-Activity: Create Remaining Entity Types

Creates the remaining healthcare entities.

##### Department

| Property | Type |
|-----------|--------|
| DepartmentId | Integer |
| DepartmentName | String |
| HospitalId | Integer |
| Floor | Integer |

Entity Key:

```text
DepartmentId
```

##### Room

| Property | Type |
|-----------|--------|
| RoomId | Integer |
| RoomNumber | String |
| DepartmentId | Integer |
| RoomType | String |

Entity Key:

```text
RoomId
```

##### Patient

| Property | Type |
|-----------|--------|
| PatientId | Integer |
| FirstName | String |
| LastName | String |
| DateOfBirth | DateTime |
| AdmissionDate | DateTime |
| CurrentRoomId | Integer |

Entity Key:

```text
PatientId
```

##### VitalSignEquipment

| Property | Type |
|-----------|--------|
| EquipmentId | String |
| PatientId | Integer |
| RoomId | Integer |
| EquipmentType | String |
| MonitoringStartDate | DateTime |

Entity Key:

```text
EquipmentId
```

- [ ] Create all remaining entity types.
- [ ] Add their properties.
- [ ] Define their entity keys.
- [ ] Verify all five entities exist.

---

### Activity 6: Create Relationship Types

Creates relationships between ontology entities.

#### Sub-Activity: Define Relationships

- [ ] Create relationship `contains` from Hospital to Department.
- [ ] Create relationship `has` from Department to Room.
- [ ] Create relationship `assignedTo` from Patient to Room.
- [ ] Create relationship `monitors` from VitalSignEquipment to Patient.
- [ ] Create relationship `locatedIn` from VitalSignEquipment to Room.

Relationship summary:

| Relationship | Origin | Target |
|-------------|--------|--------|
| contains | Hospital | Department |
| has | Department | Room |
| assignedTo | Patient | Room |
| monitors | VitalSignEquipment | Patient |
| locatedIn | VitalSignEquipment | Room |

---

### Activity 7: Bind Entity Types

Associates ontology entities with physical data sources.

#### Sub-Activity: Bind Hospital

Maps Hospital properties to Lakehouse data.

- [ ] Bind Hospital to `hospitals`.
- [ ] Verify property mappings.
- [ ] Save the binding.

#### Sub-Activity: Bind Department

- [ ] Bind Department to `departments`.
- [ ] Verify mappings.
- [ ] Save.

#### Sub-Activity: Bind Room

- [ ] Bind Room to `rooms`.
- [ ] Verify mappings.
- [ ] Save.

#### Sub-Activity: Bind Patient

- [ ] Bind Patient to `patients`.
- [ ] Verify mappings.
- [ ] Save.

#### Sub-Activity: Bind Static VitalSignEquipment Data

Binds equipment reference information.

- [ ] Bind VitalSignEquipment to `vitalsignequipment`.
- [ ] Verify:
  - [ ] EquipmentId
  - [ ] PatientId
  - [ ] RoomId
  - [ ] EquipmentType
  - [ ] MonitoringStartDate
- [ ] Save the binding.

#### Sub-Activity: Bind Time-Series Data

Associates readings with monitoring equipment.

Relationship key:

```text
EquipmentId
```

Time-series properties:

| Property | Type |
|-----------|-----------|
| ReadingId | Timeseries<String> |
| HeartRate | Timeseries<Integer> |
| OxygenSaturation | Timeseries<Integer> |
| RespiratoryRate | Timeseries<Integer> |

- [ ] Add the Eventhouse source.
- [ ] Select `VitalSignsReadings`.
- [ ] Configure EquipmentId relationship mapping.
- [ ] Verify all time-series properties.
- [ ] Set Timestamp as the time-series column.
- [ ] Save the configuration.

> [!IMPORTANT]
> Keep the original `EquipmentId` entity key bound to the primary source. Do not create duplicate key properties.

---

### Activity 8: Configure Relationships

Defines property mappings between entities.

#### Sub-Activity: Configure Hospital-Department

Maps hospitals to their departments.

- [ ] Select relationship `contains`.
- [ ] Disable **Use mapping table**.
- [ ] Map:
  
```text
Hospital.HospitalId
=
Department.HospitalId
```

- [ ] Save the relationship.

#### Sub-Activity: Configure Remaining Relationships

Configure the following mappings:

| Relationship | Origin Property | Target Property |
|-------------|-----------------|-----------------|
| has | Department.DepartmentId | Room.DepartmentId |
| assignedTo | Patient.CurrentRoomId | Room.RoomId |
| monitors | VitalSignEquipment.PatientId | Patient.PatientId |
| locatedIn | VitalSignEquipment.RoomId | Room.RoomId |

For each relationship:

- [ ] Open the relationship configuration.
- [ ] Leave **Use mapping table** disabled.
- [ ] Configure the property pair.
- [ ] Save the relationship.

---

### Activity 9: Validate the Ontology

Confirms successful ontology creation and configuration.

#### Sub-Activity: Verify Entities

- [ ] Open Room instances.
- [ ] Verify 10 room records exist.
- [ ] Verify room `ICU-302`.
- [ ] Verify:
  - [ ] RoomId = 2
  - [ ] DepartmentId = 1
  - [ ] RoomType = Critical Care

Expected entities:

| Entity | Count |
|----------|---------|
| Hospital | 1 |
| Department | 3 |
| Room | 10 |
| Patient | 5 |
| VitalSignEquipment | 5 |

#### Sub-Activity: Verify Time-Series Configuration

- [ ] Open VitalSignEquipment configuration.
- [ ] Verify `EquipmentId` remains the entity key.
- [ ] Verify `RoomId` binding.
- [ ] Verify time-series bindings:
  - [ ] ReadingId
  - [ ] HeartRate
  - [ ] OxygenSaturation
  - [ ] RespiratoryRate

#### Sub-Activity: Verify Relationships

- [ ] Verify all relationship types exist.
- [ ] Reopen each relationship.
- [ ] Confirm configured property pairs.

### Expected Result

A complete healthcare ontology containing:

- Five entity types
- Five relationship types
- Lakehouse-based static data
- Eventhouse-based time-series data
- Configured keys
- Bound entity properties
- Working relationship mappings

---

## Media

The original lab contains screenshots illustrating:

- Lakehouse creation
- Eventhouse creation
- Ontology canvas layout
- Entity configuration
- Relationship configuration
- Time-series property bindings
- Instance validation

---

## Additional Information

### Ontology Data Model

```text
Hospital
 └─ contains
     Department
        └─ has
            Room

Patient
 └─ assignedTo → Room

VitalSignEquipment
 ├─ monitors → Patient
 └─ locatedIn → Room
```

### Optional Next Step

Explore ontology graph materialization after completing the lab.

---

## References

- [Fabric Trial](https://aka.ms/fabrictrial)
- [Materialize a Graph from an Ontology](https://learn.microsoft.com/fabric/iq/ontology/how-to-use-ontology-graph)
- [Microsoft Fabric Home](https://app.fabric.microsoft.com/home?experience=fabric)
- [Ontology Overview Tenant Settings](https://learn.microsoft.com/fabric/iq/ontology/overview-tenant-settings)
- [Sample Data ZIP File](https://github.com/MicrosoftLearning/mslearn-fabric/raw/main/Allfiles/Labs/23-24/sample-data.zip)
- [Support for Fabric Preview Features](https://learn.microsoft.com/fabric/fundamentals/preview)
```**
