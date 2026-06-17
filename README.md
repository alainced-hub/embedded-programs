1. Fingerprint-Based Employee Attendance System
System Description

The Fingerprint-Based Employee Attendance System is an automated attendance management solution designed to record employee attendance using biometric fingerprint authentication. The system utilizes an ESP32 microcontroller, a fingerprint sensor, a 16x4 LCD display, and Google Sheets integrated through Google Apps Script for cloud-based data storage.

When an employee places their finger on the fingerprint sensor, the ESP32 verifies the fingerprint against stored templates. If the fingerprint is recognized, the system records the employee's attendance details, including employee ID, date, and time. The attendance record is then transmitted via Wi-Fi to a Google Apps Script web service, which automatically stores the information in a Google Sheet for monitoring and reporting purposes.

The LCD provides real-time feedback such as employee identification, attendance status, and connection status. This system eliminates manual attendance registers, reduces fraud associated with proxy attendance, and provides centralized attendance records accessible from anywhere.

Main Features
Biometric fingerprint authentication
Real-time attendance recording
Automatic date and time logging
Cloud storage using Google Sheets
Wi-Fi connectivity through ESP32
Attendance reports and monitoring
LCD status display
Applications
Offices
Schools
Factories
Government institutions
 <img width="810" height="1080" alt="WhatsApp Image 2026-06-16 at 4 29 25 PM" src="https://github.com/user-attachments/assets/7017f9f1-2601-4818-bd18-9d0c38433c86" />

 <img width="810" height="1080" alt="WhatsApp Image 2026-06-16 at 4 29 25 PM" src="https://github.com/user-attachments/assets/9b24e963-6709-4737-ba40-b1a56cfdcb66" />


2. RFID-Based Electronic Door Lock System
System Description

The RFID-Based Electronic Door Lock System is a secure access control solution that uses RFID technology to authenticate users before granting access to a protected area. The system consists of an Arduino Uno, an RFID reader (MFRC522), authorized RFID cards/tags, a 20x4 LCD display, and a servo motor acting as the door locking mechanism.

When an RFID card is presented to the reader, the Arduino reads the card's unique identifier (UID) and compares it against a list of authorized cards stored in memory. If the card is authorized, the servo motor rotates to unlock the door for a predefined period before automatically returning to the locked position. If the card is unauthorized, access is denied and an appropriate message is displayed on the LCD.

The LCD provides user guidance and displays messages such as "Scan Card," "Access Granted," and "Access Denied." The system improves security by restricting access to authorized personnel only.

Main Features
RFID card authentication
Automatic door locking and unlocking
Real-time LCD notifications
Fast access verification
Unauthorized access prevention
Low-cost security solution
Applications
Offices
Laboratories
Server rooms
Residential homes
School facilities
 <img width="810" height="1080" alt="WhatsApp Image 2026-06-16 at 4 29 23 PM" src="https://github.com/user-attachments/assets/dc687dd8-6a50-4ca7-bb7b-6c8db6f3be44" />
<img width="810" height="1080" alt="WhatsApp Image 2026-06-16 at 4 29 34 PM" src="https://github.com/user-attachments/assets/b4892aed-f68e-482e-bead-96ea9ec0596b" />

 

3. Smart School Public Phone System
System Description

The Smart School Public Phone System is a communication platform designed to allow students to contact their parents or guardians through a controlled and monitored phone system within the school environment. The system uses an ESP32 microcontroller, a SIM900 GSM module, and a 20x4 LCD display.

A student enters their identification number into the system. The ESP32 retrieves the student's information and registered parent or guardian contact numbers from a cloud database such as Google Sheets through a web service. The LCD displays the available contacts associated with the student.

The student selects the desired contact, and the ESP32 communicates with the SIM900 GSM module to initiate a phone call automatically. The system ensures that students only call authorized contacts stored in the database, preventing misuse of school communication resources.

The system provides a safe, efficient, and monitored communication channel between students and parents, especially during emergencies or important school-related situations.

Main Features
Student identification verification
Parent contact retrieval from cloud database
Automatic GSM call initiation
Secure and controlled communication
LCD-based user interface
Integration with Google Sheets database
Emergency communication support
Applications
Secondary schools
Boarding schools
Training institutions
Student welfare centers
Benefits
Enhances student-parent communication
Prevents unauthorized calls
Maintains communication records
Reduces operational costs
Improves student safety and welfare

 <img width="810" height="1080" alt="WhatsApp Image 2026-06-16 at 4 29 22 PM" src="https://github.com/user-attachments/assets/182b4e44-2335-41b0-b83d-7acc5f1a3beb" />
<img width="810" height="1080" alt="WhatsApp Image 2026-06-16 at 4 29 21 PM" src="https://github.com/user-attachments/assets/657e0541-04dd-4264-9030-66dab07c4759" />

 

