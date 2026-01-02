# Health Care Monitoring System

### Developed by: Team Healthy Minds
**Role in Project:** Database Architect & System Designer

### My Contributions:
In this project, I was responsible for the backend database architecture and designing the core monitoring schema.

**Key Implementations:**
1. **Database Modeling:** Designed the Entity-Relationship (ER) Diagram ensuring proper relationships between Patients, Doctors, and Health Records.
2. **Health Monitoring Module:** Created the `HealthRecord` model in `models.py` to store vital signs:
   - Blood Pressure (Systolic/Diastolic)
   - Heart Rate
   - Temperature
   - Oxygen Level (SpO2)
3. **Database Migration:** Managed Django migrations to integrate the new monitoring tables with the existing user database.

### Tech Stack:
- **Backend:** Django, SQLite
- **Language:** Python 3.12




# Health Care Monitoring System

### Developed by: Team Healthy Minds
**Role in Project:** Backend Developer (Core Logic & Operations)

### My Contributions:
My focus was on the business logic and the functional flow between doctors and patients.

**Key Implementations:**
1. **Appointment System Logic:** Developed `views.py` functions to handle appointment requests, approvals, and rejections.
2. **Data Validation Forms:** Implemented `forms.py` to ensure secure input for patient data and doctor credentials.
3. **Dashboard Logic:** Created the backend logic to fetch and display dynamic data on the Doctor and Patient dashboards.
4. **Prescription Module:** Handled the logic for generating and saving prescriptions in the database.

### Tech Stack:
- **Backend:** Django (MVT Pattern)
- **Frontend Logic:** Jinja2 Template Tags





# Health Care Monitoring System

### Developed by: Team Healthy Minds
**Role in Project:** System Administrator & Security Integrator

### My Contributions:
I was responsible for the system configuration, routing, and user authentication security.

**Key Implementations:**
1. **System Configuration:** Configured `settings.py` for static files, media handling, and database connections.
2. **URL Routing:** Designed the `urls.py` structure to ensure clean navigation between Admin, Doctor, and Patient pages.
3. **User Authentication:** Managed the Login/Signup security mechanisms for different user roles (Admin vs Doctor vs Patient).
4. **Admin Panel Management:** Customized the Django Admin interface to monitor system logs and manage user permissions.

### Tech Stack:
- **Framework:** Django 5.0+
- **Security:** Django Auth System