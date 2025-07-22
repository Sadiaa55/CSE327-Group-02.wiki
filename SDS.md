![rubaiyabintekibria]((https://mermaid.ink/img/pako:eNqtVE2P2jAQ_SuWT6zEUshuQvBhpUKFxCESartCWuXijSfBamJT22FLEf-9EwciPkpPzSGK7TfvvZnJeE8zLYAyauFnDSqDL5IXhlepIvjwzGlDXi0Ywi2Z1dbpCkx7tuHGyUxuuHIkWTbnid5KIEujc1nCLWiVNKCVtOtSWozhihdQgXK30Pm0gc6lgXdukapFND4eX16SJSNZKbMfRCtSec0evj6IAMdlaR9adLJE7HzKSAHOO-t57EIcz-fTxyOZ3x9Ileu7Sin9LARxurOfUvJeO6fVmdgqYYQL4cW-6xOyVyPZQvTJpfwqOdqzfAsn7MJBdQff2m0kbJ1lYO0nMEabjuxo98T0uhHcwTfHXW1ZhXCsdWcVsU2GjAhpNyXfzbTKpam4k1r1fKpwlezDVWUaH4pvZYEiDTKlye4MfpUiduCqGjdJfZxVwDLPcpbZhduO6iLmbw5PvfsKWEvAluVGV50U6d3piPHw_9OTf9W5tSVaV2e1pn1aGCkoy3lpoU9x5CrerOm-oU6pW-PcpJThp4Cc16Uv-QHjcHretK4oc6bGSKPrYt3x1P6fOA54t2tACTAzXStH2WgceBLK9vQXLqNwEEfBKB5GQRSFkzDu0x1l8dNgMn6Oh6MoDifP8VN46NPfXnY4iIJwHIxH4wifIJxgAAiJt0jSXjP-tjn8AauTdGc?type=png)](https://mermaid.live/edit#pako:eNqtVE2P2jAQ_SuWT6zEUshuQvBhpUKFxCESartCWuXijSfBamJT22FLEf-9EwciPkpPzSGK7TfvvZnJeE8zLYAyauFnDSqDL5IXhlepIvjwzGlDXi0Ywi2Z1dbpCkx7tuHGyUxuuHIkWTbnid5KIEujc1nCLWiVNKCVtOtSWozhihdQgXK30Pm0gc6lgXdukapFND4eX16SJSNZKbMfRCtSec0evj6IAMdlaR9adLJE7HzKSAHOO-t57EIcz-fTxyOZ3x9Ileu7Sin9LARxurOfUvJeO6fVmdgqYYQL4cW-6xOyVyPZQvTJpfwqOdqzfAsn7MJBdQff2m0kbJ1lYO0nMEabjuxo98T0uhHcwTfHXW1ZhXCsdWcVsU2GjAhpNyXfzbTKpam4k1r1fKpwlezDVWUaH4pvZYEiDTKlye4MfpUiduCqGjdJfZxVwDLPcpbZhduO6iLmbw5PvfsKWEvAluVGV50U6d3piPHw_9OTf9W5tSVaV2e1pn1aGCkoy3lpoU9x5CrerOm-oU6pW-PcpJThp4Cc16Uv-QHjcHretK4oc6bGSKPrYt3x1P6fOA54t2tACTAzXStH2WgceBLK9vQXLqNwEEfBKB5GQRSFkzDu0x1l8dNgMn6Oh6MoDifP8VN46NPfXnY4iIJwHIxH4wifIJxgAAiJt0jSXjP-tjn8AauTdGc))Date: 19-07-25

# Use Case Diagram:
<img width="827" height="1111" alt="use case diagram 327" src="https://github.com/user-attachments/assets/dea803cd-6387-428e-be62-73a98e7a7798" />

# Class Diagram:
<img width="645" height="561" alt="Class Diagram 327" src="https://github.com/user-attachments/assets/560a5bd4-3336-431b-8242-0fa8135946eb" />

# Extended Use Case Diagram
## Sadia Islam Mou's(2131724642) Part:
### Use Case: Purchase Movie Ticket Online.
Actor: Customer

***

Description :

   1. View all shows' names ( old, new, upcoming)
   2. Available Movies, Tickets.
   3. View Date and Time.

***
Exception :

   1. Required page not found.
   2. Database error.
***

Pre Condition:

   1. Users can read and write in English.
   2. Users have devices that support internet service.
   3. Users have internet connection.
   4. Users should be familiar with browsing and can interact with mobile applications.
***

Post Condition:

   1. Successful: Ticket purchasing complete.
   2. Unsuccessful: Stay on the same page.

### Use Case: Selecting Movie Seats.
Actor - Customer
***
Description:
   1. Viewing seating layout.
   2. Showing seat availability, preferences and seat information.
***
Exception :
   1. Required page not found.
   2. Database Error.
***
Pre Condition:

   1. Users can read and write in English.
   2. Users have devices that support internet service.
   3. Users have internet connection.
   4. Users should familiar with browsing and can interact with mobile application.
***

Post Condition:

   1. Successful: Pre Booking complete.
   2. Unsuccessful: Stay on the same page or show an error while completing the process.

## Shazneen Rahman's (2111390642) Part:
##  Use Case: Digital Ticket Access

**Actor:** Customer

---

###  Description

After successfully purchasing or pre-booking a ticket, the system automatically generates a **digital ticket** in the user’s account.

This digital ticket includes:
-  Movie Title  
-  Showtime  
- Cinema Location  
-  Seat Numbers

---

###  Exceptions

-  Required page not found (404 Error)
-  Database connection or query error

---

###  Pre-Conditions

- User can read and write in English  
- User has a device that supports internet access  
- User is connected to the internet  
- User is familiar with browsing and can interact with the mobile application

---

###  Post-Conditions

**Successful Outcome:**
>  *Congratulations! Your ticket purchase is complete. Here are the details...*

**Unsuccessful Outcome:**
>  *Stay on the same page or show an error while completing the process*

---

## Use Case: Make Payment

**Actor:** Customer

---

### Description

Customers can view:
- All show names (Old, New, Upcoming)
- Available movies and ticket options
- Date and time of each show

They proceed to make a payment to complete the ticket purchase.

---

### Exceptions

- Required page not found (404 Error)
- Database error or connectivity failure

---

### Pre-Conditions

- User can read and write in English  
- User has a device with internet capability  
- User has an active internet connection  
- User is familiar with browsing and mobile application interaction

---

### Post-Conditions

**Successful Outcome:**  
*Ticket purchasing complete.*

**Unsuccessful Outcome:**  
*Stay on the same page or display an appropriate error message.*
## Tabassum Islam's (2121625642) Part

---

### Use Case: Accessing Customer Support

**Description:**

1. User expects 24/7 access to customer support through the app.  
2. User navigates to the customer support section for assistance.

**Exception:**

1. App's customer support section is inaccessible.  
2. User does not receive a timely response from customer support.

**Precondition:**

1. Users can read and write in English.  
2. Users have devices that support internet service.  
3. Users have an internet connection.  
4. Users are familiar with browsing and can interact with mobile applications.

---

### Use Case: Setting Movie Genre Preferences  
**Actor:** User

**Description:**

1. User wants to indicate their interest in movie genres for personalized recommendations.  
2. User selects preferred genres from the provided list.

**Exception:**

1. Technical issues prevent access to genre preferences settings.  
2. App fails to save user's preferences due to server or connectivity issues.

**Precondition:**

1. Users can read and write in English.  
2. Users have devices that support internet service.  
3. Users have an internet connection.  
4. Users are familiar with browsing and can interact with mobile applications.

**Postcondition:**

- **Successful:**
  1. User selects preferred genres.  
  2. App confirms genre preferences.  
  3. User starts receiving personalized recommendations aligned with selected genres.

- **Unsuccessful:**
  1. User encounters technical issues accessing genre preferences settings.  
  2. App fails to save user's preferences due to technical errors or connectivity issues.




              
    
              

## Shifa Haque's (2131172642) Part:
### Use Case: Online Ticket Refund.
Actor: Customer

***

Description :
    Allows the customer to view the refund policy and terms and conditions related to ticket refunds.

***
Exception :

   1. Required page not found.
   2. Database error.
***

Pre Condition:

   1. Users can read and write in English.
   2. Users have devices that support internet service.
   3. Users have an internet connection.
   4. Users are familiar with browsing and can interact with mobile applications.
***

Post Condition:

   1. Successful: All terms and conditions for ticket refunds are displayed.
   2. Unsuccessful: An error message is shown indicating the issue.

### Use Case: Notification for Upcoming Movies
Actor: Customer

***

Description :
   Our application proactively notifies users about upcoming movies based on their preferences and interests. Users have the flexibility to customize their notification settings, enabling or disabling alerts for various movie-related updates within the app.

***
Exception :

   1. Required page not found.
   2. Database error.
***

Pre Condition:

   1. Users can read and write in English.
   2. Users have devices that support internet service.
   3. Users have an internet connection.
   4. Users are familiar with browsing and can interact with mobile applications.
***

Post Condition:

   1. Successful: Notification sent.
   2. Unsuccessful: An error message is shown indicating the issue.   





## Rubaiya Binte Kibria's (2122094042) Part:
### Use Case: Managing Wishlist.
Actor: Customer

***

Description :

   1. Adding Movies to Wishlist
   2. Viewing and Managing Wishlist
   3. Receiving Notifications

***

Exception Handling:

   1. Required page not found
   2. Database Error
   3. Network connectivity issues
   4. System failure to send notifications

***

Pre-Condition:

   1. User is logged into the app
   2. User has added movies to their Wishlist
   3. User's. device has an active internet connection

***

Post Condition:

   1. Successful: User can manage their Wishlist and receive notifications seamlessly
   2. Unsuccessful: App displays error messages but allows continued usage of other features

### Use Case: Digital Ticket Access
Actor: Customer

***

Description:

   1. User selects the option to rate and review a movie
   2. System displays a rating interface for the user to choose a star rating (1 to 5 stars)
   3. User submits the star rating and optionally writes a detailed review
   4. System updates the movie's average rating and adds the review to the list

***

Exception Handling:

   1. Required page not found
   2. Database Error

***

Pre-Condition:

   1. User is logged in and viewing the movie details.
   2. User's device has an active internet connection.

***

Post Condition:

   1. Successful: User's rating and review are added to the movie's details
   2. Unsuccessful: User receives an error message if the submission fails



---

# Sequence Diagram:

## Diagram By Sadia Islam Mou

<img width="512" height="681" alt="sadiaislammou" src="https://github.com/user-attachments/assets/d1cbfd40-06f7-45c1-a602-daf95be8010a" />


## Diagram By Shazneen Rahman
<img width="682" height="718" alt="tabassumislam" src="https://github.com/user-attachments/assets/8a73a479-fd8e-4017-b640-858d3b644154" />


## Diagram By Tabassum Islam
<img width="1928" height="2484" alt="shazneenrahman" src="https://github.com/user-attachments/assets/c69a85c6-a20a-4e4b-8d8a-80038066b383" />

## Diagram By Shifa Haque
<img width="851" height="1100" alt="aaa drawio" src="https://github.com/user-attachments/assets/ec5c566d-51e7-4acc-a2f2-c5b545754d88" />


