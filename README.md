<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/782a82bd-0f76-4bca-b5f1-14668f578a98" /># Create an Ontology with Fabric IQ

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
- [X] Create a new workspace.
- [X] Under **Advanced**, select a Fabric capacity or **Fabric Trial**.
- [X] Select **Apply**.
- [X] Verify that the workspace is created and empty.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/c1868b1a-37e0-4937-a8f2-c0571c6a261a" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/d8b0e2e8-e274-4891-979d-c26ab34a7a7b" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/0a8d996b-bc5f-4c7b-af32-bafe8279f50e" />

---

### Activity 2: Create the Lakehouse

Creates the primary storage location for static healthcare data.

#### Sub-Activity: Create the Lakehouse

- [X] Select **+ New item** > **Lakehouse**.
- [X] Name the lakehouse `LamnaHealthcareLH`.
- [X] Leave **Lakehouse schemas** enabled.
- [X] Select **Create**.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/7d31f671-a0cb-43dc-9f6c-9766d27bbfc7" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/e742ebf3-4267-4335-82dd-f83c60076dcd" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/112e0b88-7195-4b0c-8e05-19047aed8430" />

#### Sub-Activity: Download Sample Data

Downloads source files used by the ontology.

- [X] Download **sample-data.zip**.
- [X] Extract the contents locally.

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

- [X] Select **Get data** > **Upload files**.
- [X] Upload:
  - [X] Hospitals.csv
  - [X] Departments.csv
  - [X] Rooms.csv
  - [X] Patients.csv
  - [X] VitalSignEquipment.csv
- [X] Select **Upload**.
- [X] Wait until all uploads complete.

<img width="1919" height="1077" alt="image" src="https://github.com/user-attachments/assets/8a5f17ae-bef3-4a0e-ad1c-38012a7f7601" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/d48de257-09d4-4fd7-8991-4f34c320861c" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/42f2951a-f393-4176-8b03-b34d15bce387" />

#### Sub-Activity: Convert Files to Tables

Converts uploaded files into Lakehouse tables.

For each uploaded CSV file:

- [X] Open **Files** in Lakehouse Explorer.
- [X] Select the file ellipsis (**...**).
- [X] Select **Load to Tables** > **New table**.
- [X] Use the file name in lowercase as the table name.
- [X] Enable **Use header for column names**.
- [X] Keep the separator as comma (` , `).
- [X] Select **Load**.
- [X] Wait for completion before processing the next file.

Expected tables:

- [X] hospitals
- [X] departments
- [X] rooms
- [X] patients
- [X] vitalsignequipment

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/8a7576c7-4f77-40da-ae0e-b424938de6bd" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/2763af3e-b19b-4788-b563-a1f745209703" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/b1c84f04-83bf-46cb-b88c-86d5f0dcd42a" />


---

### Activity 3: Create the Eventhouse

Creates storage for time-series monitoring data.

#### Sub-Activity: Create the Eventhouse

- [X] Select **+ New item** > **Eventhouse**.
- [X] Name the Eventhouse `LamnaHealthcareEH`.
- [X] Select **Create**.
- [X] Open the automatically created KQL database.


<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/afcf2445-5dba-45ce-827a-60667c11ff15" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/9de56e2a-e551-4eaf-bb9d-5b381e0855e2" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/4651ab69-1669-483e-ad73-4e156dba4482" />

#### Sub-Activity: Load Vital Sign Data

Loads time-series readings into the KQL database.

- [X] Select **Get data** > **Local file**.
- [X] Create a new table named `VitalSignsReadings`.
- [X] Upload `VitalSignsReadings.csv`.
- [X] Select **Next**.
- [X] Verify:
  - [X] First row header enabled.
  - [X] Six columns detected.
  - [X] EquipmentId present.
  - [X] Timestamp present.
- [X] Select **Finish**.
- [X] Wait for ingestion to complete.
- [X] Verify the table contains **20 rows**.

Expected table:

```text
VitalSignsReadings
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/39d9a7f0-f95e-4cb1-8f66-e9dd1889bd42" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/35ae0758-46ba-41f6-b23d-25c3ee793433" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/9ac36916-4b90-4357-999f-61a83c0c77d5" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/d00bf96a-ccc5-489b-a733-09de728528df" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/ed98085f-f25b-4d16-99d5-c8365c210548" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/2ae83687-a904-4d7d-ba12-291928ae3919" />

---

### Activity 4: Create the Ontology

Creates the ontology structure.

#### Sub-Activity: Create the Ontology Item

- [X] Select **+ New item** > **Ontology (preview)**.
- [X] Name the ontology `LamnaHealthcareOntology`.
- [X] Select **Create**.
- [X] Verify the ontology canvas opens.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/50a11e83-824a-4017-9138-005a1c985571" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/09cb9b9c-13eb-4f7b-af36-25364fe48593" />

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

- [X] Create entity type **Hospital**.
- [X] Add all properties.
- [X] Save properties.
- [X] Define entity key as `HospitalId`.
- [X] Save changes.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a87ddf79-6c92-400a-a5c7-ebebe497e58e" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/2e37d85f-0791-4e09-890a-c7556aa1322c" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/c5d54caf-1ce0-4334-b9f3-5e85c26946d0" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/c7d6e265-a414-48f2-b8e9-d61bae884410" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/6937af80-3789-45b4-a8a7-1c964db84382" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a06cb277-23c1-41ec-aa47-d80ca4ba7562" />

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

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/1b2a8a77-d059-439e-85f5-2bc07ad69070" />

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

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/3fa9fa77-e0bd-41f0-abc9-3e6edee17c04" />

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

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/78b8c530-a13f-4633-b267-059ad7c32427" />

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

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a0bef459-4666-4a2f-ab09-4a9d029dd8dc" />

- [X] Create all remaining entity types.
- [X] Add their properties.
- [X] Define their entity keys.
- [X] Verify all five entities exist.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/39da0672-7b1a-4fa5-9f94-5d70f9e2367c" />

---

### Activity 6: Create Relationship Types

Creates relationships between ontology entities.

#### Sub-Activity: Define Relationships

- [X] Create relationship `contains` from Hospital to Department.
- [X] Create relationship `has` from Department to Room.
- [X] Create relationship `assignedTo` from Patient to Room.
- [X] Create relationship `monitors` from VitalSignEquipment to Patient.
- [X] Create relationship `locatedIn` from VitalSignEquipment to Room.

Relationship summary:

| Relationship | Origin | Target |
|-------------|--------|--------|
| contains | Hospital | Department |
| has | Department | Room |
| assignedTo | Patient | Room |
| monitors | VitalSignEquipment | Patient |
| locatedIn | VitalSignEquipment | Room |

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/cdc44b54-0c24-4830-9ede-fa248a7489cd" />

<img width="1916" height="1074" alt="image" src="https://github.com/user-attachments/assets/7b09d2c8-6265-422a-8e93-cb8fd5ba04aa" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/0982b4a1-592e-43b7-b8fb-1226ef59ff66" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/784367ce-65c2-4202-aec2-69a856c09d83" />

---

### Activity 7: Bind Entity Types

Associates ontology entities with physical data sources.

#### Sub-Activity: Bind Hospital

Maps Hospital properties to Lakehouse data.

- [X] Bind Hospital to `hospitals`.
- [X] Verify property mappings.
- [X] Save the binding.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/2fd9f244-7640-41b2-9164-f7163144b939" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/5b5eb336-d320-4384-a2c1-f59eb78dbfac" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/481f831a-33d6-4ca4-87c8-60bc4041d61e" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/f7ad0290-7967-4cd9-a8d4-3b3e0b657dd3" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/aabdf846-4257-413e-ae1d-fd69315c20fb" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/365c3178-d1f7-4097-87a6-63b3935a8e9d" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/2d40a77a-d311-497a-afbc-a52fc1d1a5bc" />

#### Sub-Activity: Bind Department

- [X] Bind Department to `departments`.
- [X] Verify mappings.
- [X] Save.

#### Sub-Activity: Bind Room

- [X] Bind Room to `rooms`.
- [X] Verify mappings.
- [X] Save.

#### Sub-Activity: Bind Patient

- [X] Bind Patient to `patients`.
- [X] Verify mappings.
- [X] Save.

#### Sub-Activity: Bind Static VitalSignEquipment Data

Binds equipment reference information.

- [X] Bind VitalSignEquipment to `vitalsignequipment`.
- [X] Verify:
  - [X] EquipmentId
  - [X] PatientId
  - [X] RoomId
  - [X] EquipmentType
  - [X] MonitoringStartDate
- [X] Save the binding.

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

- [X] Add the Eventhouse source.
- [X] Select `VitalSignsReadings`.
- [X] Configure EquipmentId relationship mapping.
- [X] Verify all time-series properties.
- [X] Set Timestamp as the time-series column.
- [X] Save the configuration.

> [!IMPORTANT]
> Keep the original `EquipmentId` entity key bound to the primary source. Do not create duplicate key properties.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/7dd43391-b39a-4b60-9ff0-b69dbc2c5fa4" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/2c94c5ac-0900-4f7f-91c6-945a6f08b5c4" />

<img width="1919" height="1073" alt="image" src="https://github.com/user-attachments/assets/64ebd30a-2451-427b-a52b-45edcdcba2d5" />

<img width="1919" height="1078" alt="image" src="https://github.com/user-attachments/assets/3408811b-7805-443c-8929-bf2abd86f529" />

---

### Activity 8: Configure Relationships

Defines property mappings between entities.

#### Sub-Activity: Configure Hospital-Department

Maps hospitals to their departments.

- [X] Select relationship `contains`.
- [X] Disable **Use mapping table**.
- [X] Map:
  
```text
Hospital.HospitalId
=
Department.HospitalId
```

- [X] Save the relationship.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a1fa9a07-4dbc-4424-afed-9d44bcab280d" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/43b01f62-10a6-4ebe-880f-789238ad406f" />

#### Sub-Activity: Configure Remaining Relationships

Configure the following mappings:

| Relationship | Origin Property | Target Property |
|-------------|-----------------|-----------------|
| has | Department.DepartmentId | Room.DepartmentId |
| assignedTo | Patient.CurrentRoomId | Room.RoomId |
| monitors | VitalSignEquipment.PatientId | Patient.PatientId |
| locatedIn | VitalSignEquipment.RoomId | Room.RoomId |

For each relationship:

- [X] Open the relationship configuration.
- [X] Leave **Use mapping table** disabled.
- [X] Configure the property pair.
- [X] Save the relationship.

---

### Activity 9: Validate the Ontology

Confirms successful ontology creation and configuration.

#### Sub-Activity: Verify Entities

- [X] Open Room instances.
- [X] Verify 10 room records exist.
- [X] Verify room `ICU-302`.
- [X] Verify:
  - [X] RoomId = 2
  - [X] DepartmentId = 1
  - [X] RoomType = Critical Care

Expected entities:

| Entity | Count |
|----------|---------|
| Hospital | 1 |
| Department | 3 |
| Room | 10 |
| Patient | 5 |
| VitalSignEquipment | 5 |

<img width="1914" height="1068" alt="image" src="https://github.com/user-attachments/assets/7017b2d7-d89a-40ec-bb2b-f110993f952f" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/14cc970d-ec97-4e9a-a0a0-e20eb23a8418" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/1d4d2230-fa53-4070-85bb-1b46adc11aef" />

#### Sub-Activity: Verify Time-Series Configuration

- [X] Open VitalSignEquipment configuration.
- [X] Verify `EquipmentId` remains the entity key.
- [X] Verify `RoomId` binding.
- [X] Verify time-series bindings:
  - [X] ReadingId
  - [X] HeartRate
  - [X] OxygenSaturation
  - [X] RespiratoryRate

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/d6701b83-b3a0-482d-859e-c213d0c58820" />

#### Sub-Activity: Verify Relationships

- [X] Verify all relationship types exist.
- [X] Reopen each relationship.
- [X] Confirm configured property pairs.

### Expected Result

A complete healthcare ontology containing:

- Five entity types
- Five relationship types
- Lakehouse-based static data
- Eventhouse-based time-series data
- Configured keys
- Bound entity properties
- Working relationship mappings

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/580ab0cc-416f-4149-853c-b4bd333e2839" />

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
