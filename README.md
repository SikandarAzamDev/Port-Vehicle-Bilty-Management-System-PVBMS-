# Port Vehicle & Bilty Management System (PVBMS)

### Vehicle Registration, Bilty & Transport Record Management

**Project Type:** Windows Desktop Application  
**Industry:** Transportation & Logistics  
**Deployment:** Offline Desktop Application  
**Client:** Hussain Transport (subject to permission)

---

## 1. Project Overview

The Port Vehicle & Bilty Management System (PVBMS) is a desktop application developed to manage vehicle records, bilty entries, vehicle owners, drivers and transportation details.

The main purpose of this system is to replace manual recordkeeping with a simple digital solution. It helps operators register vehicles, maintain their information, create bilty records and easily search previous transactions.

The application is designed to work offline on a Windows computer using a local database.

## 2. Project Objectives

- Maintain complete vehicle records.
- Store vehicle owner and driver information.
- Generate unique vehicle identification numbers.
- Maintain vehicle cards and related information.
- Create and print bilty documents.
- Record cargo, consignee and delivery details.
- Search and manage previous bilty records.
- Maintain organized transportation records.
- Support individual vehicle record transfer between computers.

## 3. Main Features & Modules

### 3.1 Vehicle Registration & Management

- Register new vehicles.
- Store vehicle registration numbers and types.
- Maintain owner and driver information.
- Save contact and identification details.
- View and manage individual vehicle records.

### 3.2 Vehicle Identification & QR Code

- Unique identification for each registered vehicle.
- QR code generation for vehicle identification.
- Quick access to vehicle information.
- Vehicle record lookup using identification details.

### 3.3 Vehicle Card Management

- Individual vehicle identification cards.
- Vehicle and owner details.
- Driver information.
- Card status management.
- Blocking and unblocking controls, where implemented.

### 3.4 Bilty Management

- Automatic bilty number generation.
- Vehicle information and identification.
- Consignee / Importer details.
- Cargo and goods information.
- Delivery destination.
- Quantity and other relevant details.
- Bilty record saving and printing.
- Previous bilty record management.

### 3.5 Cargo & Transportation Records

The system maintains transportation information related to vehicles and their assigned goods.

It helps operators check:

- Which vehicle is carrying the goods.
- What type of cargo is being transported.
- Who the consignee or importer is.
- Where the goods are being collected.
- Where the goods are to be delivered.

### 3.6 Search & Record Management

- Search registered vehicles.
- Find previous bilty records.
- View individual vehicle details.
- Maintain organized records.
- Access historical transportation information.

## 4. Individual Vehicle Card Export & Import

One of the important parts of the system is the individual vehicle record transfer process.

The system is designed to transfer vehicle records from a developer computer to an offline operator computer using USB storage.

### How It Works

**Step 1 – Vehicle Registration**

Vehicle details, owner information and driver records are prepared and saved in the developer system.

**Step 2 – Individual Card Creation**

A separate vehicle identification card and unique record are created for each vehicle.

**Step 3 – Export Vehicle Record**

Each vehicle card is exported as an individual file containing its related vehicle information.

**Step 4 – USB Transfer**

The exported files are copied to a USB storage device and transferred to the operator computer.

**Step 5 – Import Vehicle Record**

The authorized import process reads the individual file and registers the vehicle information in the local database.

**Step 6 – Record Verification**

The system is designed to check duplicate records and verify the imported data before saving it.

Each vehicle has its own separate export file. Multiple vehicle files can be transferred through USB without combining them into one package.

## 5. Offline Desktop Architecture

The application is developed as a Windows desktop application using WPF.

It uses a local SQLite database to store vehicle information, bilty records and related data.

The main purpose of this architecture is to allow the operator to use the software without requiring a continuous internet connection.

The system is initially designed for a single operator computer, with future expansion considered for multiple computers.

## 6. Database & Data Management

The application uses SQLite for local data storage and Entity Framework Core for database operations.

Database management includes:

- Vehicle records.
- Owner and driver information.
- Bilty transactions.
- Individual vehicle identification.
- Record searching and retrieval.
- Database migrations and table management.

## 7. Technology Stack

| Component | Technology |
|---|---|
| Application Type | Windows Desktop |
| Framework | WPF |
| Programming Language | C# |
| User Interface | XAML |
| Database | SQLite |
| ORM | Entity Framework Core |
| Development Environment | Visual Studio 2026 |
| Operating System | Windows |
| Data Transfer | USB Storage |
| Identification | QR Code (as implemented) |

## 8. Security & Record Management

The system design includes:

- Controlled access to management functions.
- Individual vehicle record management.
- Separate export files for each vehicle.
- Duplicate record checking.
- Vehicle card status management.
- Preservation of previous bilty records.
- Local database storage.

## 9. Project Objective & Outcome

The main objective of PVBMS is to make vehicle and bilty management easier, faster and more organized.

It provides a digital way to manage vehicle information, transportation details and bilty records while reducing manual paperwork.

The offline desktop approach also makes the system suitable for operations where continuous internet access is not available.

## 10. Project Demonstration

This repository presents the system overview, selected interface screenshots, database design and working procedures.

All demonstration screenshots and sample records should use fictional information and must not contain confidential client or operational data.

---

**Developed & Designed by:** Sikandar Azam

**Project:** Port Vehicle & Bilty Management System (PVBMS)

**Application:** WPF Desktop Software

