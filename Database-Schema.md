**Overview**

This document describes the database schema designed to support the **Chayachobi: Ticket Management System** It covers all tables, their fields, data types, primary keys, foreign keys, and relationships relevant to the features provided in the system.
# Database Schema for Chayachobi Ticket Management System

## Tables

### 1. Users
| Column       | Data Type              | Description                    |
|--------------|------------------------|--------------------------------|
| UserID       | INT PRIMARY KEY        | Unique identifier for user    |
| Name         | VARCHAR(100)           | User’s full name              |
| Email        | VARCHAR(100) UNIQUE    | User’s email address          |
| PasswordHash | VARCHAR(255)           | Hashed password               |
| Phone        | VARCHAR(20)            | Contact number                |
| ProfilePicURL| TEXT                   | URL to profile picture        |
| Role         | ENUM('customer','admin')| User role                    |
| LastLogin    | DATETIME               | Last login timestamp          |
| CreatedAt    | DATETIME DEFAULT NOW() | Account creation time         |

### 2. Movies
| Column       | Data Type                        | Description                               |
|--------------|--------------------------------|-------------------------------------------|
| MovieID      | INT PRIMARY KEY AUTO_INCREMENT | Unique identifier for each movie          |
| Title        | VARCHAR(200)                   | Movie title                               |
| Description  | TEXT                          | Brief synopsis or description             |
| GenreID      | INT                           | Foreign key linking to Genres table       |
| Language     | VARCHAR(50)                   | Language of the movie                      |
| Duration     | INT                           | Duration in minutes                        |
| PosterURL    | TEXT                          | URL to movie poster image                  |
| TrailerURL   | TEXT                          | URL to movie trailer video                 |
| Director     | VARCHAR(100)                  | Director’s name                           |
| ReleaseDate  | DATE                          | Official release date                      |

### 3. Genres

| Column    | Data Type                        | Description                |
|-----------|--------------------------------|----------------------------|
| GenreID   | INT PRIMARY KEY AUTO_INCREMENT | Unique genre identifier    |
| GenreName | VARCHAR(50)                   | Name of the genre           |

### 4. UserGenrePreferences

| Column  | Data Type | Description                       |
|---------|-----------|---------------------------------|
| UserID  | INT       | Foreign key to Users             |
| GenreID | INT       | Foreign key to Genres            |

*Composite Primary Key: (UserID, GenreID)*

---

### 5. Wishlist

| Column   | Data Type                        | Description                   |
|----------|--------------------------------|-------------------------------|
| UserID   | INT                            | Foreign key to Users           |
| MovieID  | INT                            | Foreign key to Movies          |
| AddedAt  | DATETIME DEFAULT CURRENT_TIMESTAMP | Timestamp when added to wishlist |

*Composite Primary Key: (UserID, MovieID)*

---

### 6. Halls

| Column     | Data Type                        | Description                       |
|------------|--------------------------------|---------------------------------|
| HallID     | INT PRIMARY KEY AUTO_INCREMENT | Unique identifier for each hall  |
| Name       | VARCHAR(100)                   | Name of the hall                 |
| Location   | VARCHAR(255)                   | Physical location or address     |
| TotalSeats | INT                           | Total number of seats available  |

---

### 7. Seats

| Column    | Data Type                        | Description                           |
|-----------|--------------------------------|-------------------------------------|
| SeatID    | INT PRIMARY KEY AUTO_INCREMENT | Unique seat identifier               |
| HallID    | INT                            | Foreign key to Halls                 |
| SeatNumber| VARCHAR(10)                   | Seat label (e.g., A10)               |
| Row       | CHAR(1)                       | Row identifier                      |
| Column    | INT                           | Column number                      |

---

### 8. Showtimes

| Column       | Data Type                        | Description                      |
|--------------|--------------------------------|--------------------------------|
| ShowtimeID   | INT PRIMARY KEY AUTO_INCREMENT | Unique showtime identifier      |
| MovieID      | INT                            | Foreign key to Movies           |
| HallID       | INT                            | Foreign key to Halls            |
| StartTime    | DATETIME                      | Show start time                 |
| EndTime      | DATETIME                      | Show end time                   |
| PricePerSeat | DECIMAL(10,2)                 | Price per ticket seat           |

---

### 9. Bookings

| Column        | Data Type                        | Description                        |
|---------------|--------------------------------|----------------------------------|
| BookingID     | INT PRIMARY KEY AUTO_INCREMENT | Unique booking identifier         |
| UserID        | INT                            | Foreign key to Users              |
| ShowtimeID    | INT                            | Foreign key to Showtimes          |
| BookingTime   | DATETIME DEFAULT CURRENT_TIMESTAMP | Timestamp of booking          |
| TotalAmount   | DECIMAL(10,2)                 | Total amount paid                 |
| PaymentStatus | ENUM('pending', 'paid', 'refunded') | Payment status                |
| TicketURL     | TEXT                          | URL for digital ticket access    |
| QRCodeURL    | TEXT                           | URL to QR code image for ticket  |

---

### 10. BookedSeats

| Column    | Data Type | Description               |
|-----------|-----------|---------------------------|
| BookingID | INT       | Foreign key to Bookings   |
| SeatID    | INT       | Foreign key to Seats      |

*Composite Primary Key: (BookingID, SeatID)*

---

### 11. Payments

| Column       | Data Type                        | Description                       |
|--------------|--------------------------------|---------------------------------|
| PaymentID    | INT PRIMARY KEY AUTO_INCREMENT | Unique payment identifier        |
| BookingID    | INT                            | Foreign key to Bookings          |
| PaymentMethod| VARCHAR(50)                   | Method of payment (e.g., card)  |
| PaymentTime  | DATETIME                      | Payment timestamp                |
| Amount       | DECIMAL(10,2)                 | Amount paid                     |
| RefundStatus | ENUM('not_requested', 'pending', 'refunded') | Refund status          |

---

### 12. RefundRequests

| Column     | Data Type                        | Description                       |
|------------|--------------------------------|---------------------------------|
| RefundID   | INT PRIMARY KEY AUTO_INCREMENT | Unique refund request identifier |
| BookingID  | INT                            | Foreign key to Bookings           |
| UserID     | INT                            | Foreign key to Users              |
| RequestDate| DATETIME DEFAULT CURRENT_TIMESTAMP | Date refund requested          |
| Status     | ENUM('pending', 'approved', 'rejected') | Refund request status       |
| Reason     | TEXT                          | Reason for refund request         |

---

### 13. Reviews

| Column     | Data Type                        | Description                       |
|------------|--------------------------------|---------------------------------|
| ReviewID   | INT PRIMARY KEY AUTO_INCREMENT | Unique review identifier          |
| UserID     | INT                            | Foreign key to Users              |
| MovieID    | INT                            | Foreign key to Movies             |
| Rating     | INT CHECK (Rating BETWEEN 1 AND 5) | Rating score (1 to 5)          |
| ReviewText | TEXT                          | User’s written review             |
| CreatedAt  | DATETIME DEFAULT CURRENT_TIMESTAMP | Review submission date        |

---

### 14. SupportTickets

| Column       | Data Type                        | Description                       |
|--------------|--------------------------------|---------------------------------|
| TicketID     | INT PRIMARY KEY AUTO_INCREMENT | Unique support ticket identifier  |
| UserID       | INT                            | Foreign key to Users              |
| Subject      | VARCHAR(200)                   | Subject of support request        |
| Message      | TEXT                          | User's message or problem detail  |
| ReplyMessage | TEXT                          | Admin’s reply (if any)            |
| Status       | ENUM('open', 'in_progress', 'closed') | Current ticket status      |
| CreatedAt    | DATETIME DEFAULT CURRENT_TIMESTAMP | Ticket creation date           |
| UpdatedAt    | DATETIME                      | Last update timestamp             |

---

### 15. NotificationPreferences

| Column                 | Data Type                        | Description                      |
|------------------------|--------------------------------|--------------------------------|
| UserID                 | INT PRIMARY KEY                 | Foreign key to Users            |
| WantsUpcomingMovieEmails| BOOLEAN DEFAULT TRUE            | User preference for notifications |

---

### Optional: MovieCast (If detailed cast info is required)

| Column    | Data Type                        | Description                   |
|-----------|--------------------------------|-------------------------------|
| MovieID   | INT                            | Foreign key to Movies          |
| ActorName | VARCHAR(100)                   | Actor's name                  |
| RoleName  | VARCHAR(100)                   | Character played              |

*Composite Primary Key: (MovieID, ActorName)*

##  Table Relationships Summary

- One **User** ➝ Many **Bookings**, **Reviews**, **SupportTickets**, **RefundRequests**
- One **Movie** ➝ Many **Showtimes**, **Reviews**, **Wishlist Entries**
- One **Genre** ➝ Many **Movies**
- One **Hall** ➝ Many **Showtimes**, **Seats**
- One **Showtime** ➝ Many **Bookings**, One **Movie**, One **Hall**
- One **Booking** ➝ One **User**, Many **BookedSeats**, One **Payment**
- One **User** ➝ Many **Genre Preferences**

