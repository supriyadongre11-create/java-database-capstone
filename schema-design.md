# Smart Clinic Management System – Schema Design

## MySQL Database Design

MySQL is used to store structured and relational information for the Smart Clinic Management System.

The database maintains patient details, doctor information, administrator accounts, appointments, doctor availability, prescriptions and payments.

The following tables are designed to support the clinic's main operations.

### 1. Table: patients

Stores information about registered patients.

| Column | Data Type | Constraints |
|---|---|---|
| id | BIGINT | Primary Key, Auto Increment |
| first_name | VARCHAR(50) | NOT NULL |
| last_name | VARCHAR(50) | NOT NULL |
| email | VARCHAR(100) | NOT NULL, UNIQUE |
| phone | VARCHAR(15) | NOT NULL |
| date_of_birth | DATE | NOT NULL |
| gender | VARCHAR(20) | |
| address | VARCHAR(255) | |
| blood_group | VARCHAR(5) | |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**Design considerations:**
- Every patient has a unique ID.
- Email addresses must be unique.
- Phone numbers are stored as VARCHAR to support country codes.
- Patient appointment history should be retained.
- Patient records should preferably be deactivated or anonymized rather than physically deleted when historical medical records must be preserved.

### 2. Table: doctors

Stores doctor profiles and professional information.

| Column | Data Type | Constraints |
|---|---|---|
| id | BIGINT | Primary Key, Auto Increment |
| first_name | VARCHAR(50) | NOT NULL |
| last_name | VARCHAR(50) | NOT NULL |
| email | VARCHAR(100) | NOT NULL, UNIQUE |
| phone | VARCHAR(15) | NOT NULL |
| specialization | VARCHAR(100) | NOT NULL |
| qualification | VARCHAR(150) | |
| license_number | VARCHAR(50) | NOT NULL, UNIQUE |
| experience_years | INT | DEFAULT 0 |
| consultation_fee | DECIMAL(10,2) | NOT NULL |
| is_active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**Design considerations:**
- Each doctor has a unique license number.
- Consultation fees must be non-negative.
- Doctors can have multiple appointments.
- Inactive doctors cannot receive new appointments.

### 3. Table: admin

Stores administrator login and account information.

| Column | Data Type | Constraints |
|---|---|---|
| id | BIGINT | Primary Key, Auto Increment |
| full_name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(100) | NOT NULL, UNIQUE |
| password_hash | VARCHAR(255) | NOT NULL |
| phone | VARCHAR(15) | |
| is_active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**Design considerations:**
- Each administrator has a unique email address.
- Passwords must be stored as secure BCrypt hashes.
- Only authorized administrators can manage clinic operations.

### 4. Table: appointments

Stores appointment details between patients and doctors.

| Column | Data Type | Constraints |
|---|---|---|
| id | BIGINT | Primary Key, Auto Increment |
| patient_id | BIGINT | Foreign Key → patients(id), NOT NULL |
| doctor_id | BIGINT | Foreign Key → doctors(id), NOT NULL |
| appointment_time | DATETIME | NOT NULL |
| reason | VARCHAR(500) | |
| status | VARCHAR(20) | DEFAULT 'SCHEDULED' |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**Appointment status values:**
- SCHEDULED
- CONFIRMED
- COMPLETED
- CANCELLED

**Design considerations:**
- Every appointment belongs to one patient and one doctor.
- A patient can have multiple appointments.
- A doctor can have multiple appointments.
- A doctor must not have overlapping active appointments.
- Appointment history should be retained even if a patient or doctor becomes inactive.
- Foreign keys should use ON DELETE RESTRICT to prevent accidental deletion of historical appointment records.
- Appointment conflicts must be checked by the application during booking.

### 5. Table: doctor_availability

Stores available working hours and time slots for doctors.

| Column | Data Type | Constraints |
|---|---|---|
| id | BIGINT | Primary Key, Auto Increment |
| doctor_id | BIGINT | Foreign Key → doctors(id), NOT NULL |
| available_date | DATE | NOT NULL |
| start_time | TIME | NOT NULL |
| end_time | TIME | NOT NULL |
| is_available | BOOLEAN | DEFAULT TRUE |

**Design considerations:**
- Each doctor can have multiple availability slots.
- End time must be later than start time.
- The application must prevent overlapping availability slots.
- Booked appointment slots must not be offered to other patients.

### 6. Table: prescriptions

Stores prescriptions created by doctors for patients.

| Column | Data Type | Constraints |
|---|---|---|
| id | BIGINT | Primary Key, Auto Increment |
| appointment_id | BIGINT | Foreign Key → appointments(id), NOT NULL |
| medication_name | VARCHAR(150) | NOT NULL |
| dosage | VARCHAR(100) | NOT NULL |
| frequency | VARCHAR(100) | NOT NULL |
| duration | VARCHAR(100) | |
| instructions | TEXT | |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**Design considerations:**
- A prescription is associated with a specific appointment.
- One appointment can have multiple prescribed medicines.
- Prescription history should be retained for medical reference.
- Only authorized doctors should create or modify prescriptions.

### 7. Table: payments

Stores payment transactions for clinic appointments.

| Column | Data Type | Constraints |
|---|---|---|
| id | BIGINT | Primary Key, Auto Increment |
| appointment_id | BIGINT | Foreign Key → appointments(id), NOT NULL |
| amount | DECIMAL(10,2) | NOT NULL |
| payment_method | VARCHAR(30) | NOT NULL |
| payment_status | VARCHAR(20) | DEFAULT 'PENDING' |
| transaction_reference | VARCHAR(100) | UNIQUE |
| payment_date | DATETIME | |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**Design considerations:**
- Payments are associated with appointments.
- Payment status can be PENDING, PAID, FAILED or REFUNDED.
- Multiple payment attempts can be recorded for an appointment.
- Payment transaction history should not be deleted.

### MySQL Relationships Summary

| Relationship | Type |
|---|---|
| Patients → Appointments | One-to-Many |
| Doctors → Appointments | One-to-Many |
| Doctors → Doctor Availability | One-to-Many |
| Appointments → Prescriptions | One-to-Many |
| Appointments → Payments | One-to-Many |
| Admin | Independent administrative account |

### Data Integrity and Constraints

1. Primary keys uniquely identify every record.
2. Foreign keys maintain relationships between tables.
3. UNIQUE constraints prevent duplicate email addresses and license numbers.
4. NOT NULL constraints ensure required information is provided.
5. AUTO_INCREMENT generates unique numeric IDs.
6. CHECK constraints and application validations prevent invalid values.
7. Historical appointment and payment information must be retained.
8. Doctor scheduling must prevent overlapping appointments.

Email and phone formats will additionally be validated in the Java application using Jakarta Bean Validation.

---

## MongoDB Collection Design

MongoDB is used to store flexible document-based information that does not require a rigid relational structure.

For the Smart Clinic Management System, MongoDB will store patient feedback, doctor feedback and additional comments related to appointments.

### Collection: feedback

The feedback collection stores patient reviews and comments about their clinic experience.

**Example MongoDB Document:**

```json
{
  "_id": "ObjectId('64abc123456')",
  "patientId": 101,
  "doctorId": 201,
  "appointmentId": 501,
  "rating": 5,
  "comments": "The doctor was very helpful and explained the treatment clearly.",
  "feedbackType": "DOCTOR_CONSULTATION",
  "tags": [
    "Professional",
    "Friendly",
    "Good_Communication"
  ],
  "clinicExperience": {
    "waitingTime": "Short",
    "staffBehavior": "Excellent",
    "cleanliness": "Very_Good"
  },
  "metadata": {
    "source": "WEB_APPLICATION",
    "submittedBy": "PATIENT",
    "verified": true
  },
  "createdAt": "2026-12-18T10:30:00Z"
}
```

### MongoDB Design Considerations

1. MongoDB documents use a unique ObjectId.
2. Patient, doctor and appointment IDs reference corresponding MySQL records.
3. Full patient and doctor objects are not embedded to avoid unnecessary duplication.
4. Nested documents store additional clinic experience information.
5. Arrays allow multiple feedback tags.
6. Additional fields can be introduced without modifying a fixed database schema.
7. Feedback can be stored independently from appointment records.
8. Access to patient feedback must be controlled according to user permissions.

### Why MongoDB?

MongoDB is suitable for feedback because:
- Feedback structures can vary.
- Additional metadata can be added easily.
- Nested documents and arrays are supported.
- The structure can evolve without changing relational tables.
- Feedback information can be retrieved efficiently using indexed fields.

### Future Enhancements

The MongoDB database can also support:
- Doctor-patient chat messages.
- Patient activity logs.
- Appointment notifications.
- Medical document metadata.
- Uploaded report information.

### Conclusion

The Smart Clinic Management System uses MySQL for structured and relational information such as patients, doctors, appointments, prescriptions and payments.

MongoDB is used for flexible information such as feedback, nested metadata and additional patient experience details.

Using both databases provides a flexible and scalable data architecture for the clinic management application.
