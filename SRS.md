# Software Requirements Specification
for

## Chayachobi Mobile Application
Prepared by
.....................................................

Sadia Islam Mou - 2131724642

Shazneen Rahman - 2111390642

Rubaiya Binte Kibria - 2122094042

Shifa Haque - 2131172642

Tabassum Islam - 2121625642

.....................................................

North South University

Software Engineering (CSE - 327)

1 July 2025

# Chapter 1
## Introduction:
In today's fast-paced entertainment world, the call for hassle-free ticketing options is louder than ever. With cinemas offering more immersive experiences, the importance of smooth ticket management systems cannot be overstated. That is where Chayachobi steps in – a mobile app designed to transform how movie lovers handle their tickets online.

## 1.1 Purpose:

## 1.2 Intended Audience:

## 1.3 Intended Use:
### 1.3.1 Developers:


### 1.3.2 Project Testers:


### 1.3.3 Marketing Department:


## 1.4 Product Scope:
Chayachobi represents a groundbreaking mobile app that seeks to revolutionize how users engage with movie ticketing. With a focus on delivering a smooth and convenient platform, it enables movie enthusiasts to effortlessly handle their ticketing requirements using their smartphones. Here's what Chayachobi has in store for you:

Users can buy tickets from our mobile application.
Users can pre-book upcoming movie tickets from our mobile application.
Users will get digital movie tickets.
Users can select their seat plan from the mobile application.
Users can refund their tickets. (with condition)
Users will get notifications for upcoming movies.
Users can show their interest in their specific genre of movies.
Users can review any movies that are showing on the screen.
Users are provided with multiple payment choices.(bKash, Nagad, Debit Card, Credit Card)
Users will get 24/7 customer support.
The objective of our mobile application is to:
Give users simplify their ticket purchasing directly from their smartphone.
Give users a flexible ticket management system.
Goals:
Our goal is to make movie tickets easier to access.
Provide the best movie experience to our users.
Movie lovers can watch their demanding movies on the big screen.
## 1.5 Risk Definition:

# Chapter 2
## Overall Description
We are developing a mobile-based application, “Chayachobi” to help moviegoers to access their movie tickets digitally. our goal is to make buying movie tickets a breeze. We want to connect movie lovers with ticket sellers, giving them plenty of choices for buying, swapping, and organizing tickets. Our app will have a user-friendly design, making it easy for users to browse different movie genres, pick their seats, and securely pay for their tickets.

## 2.1 User Classes and Characteristics

## 2.2 User Needs

## 2.3 Operating Environment
Chayachobi will be a mobile-based application accessible through a standard on any device with an internet connection. It should be compatible with mobile device platforms (Android, iOS).

Platform: Android, iOS
Programming Language: Dart
Framework: Flutter
Database: Firebase
## 2.4 Constraints

## 2.5 Assumptions

# Chapter 3
## Requirements
## 3.1 Functional Requirements
**1. Use Case: Purchasing Tickets**

**User Story: As a movie enthusiast, I want to be able to buy tickets directly from the Cine Ticket mobile application, so I can easily secure my seats for the movie I want to watch.**

**Confirmation:**
1. Upon completing the ticket purchase, the user receives a confirmation email with details of their booking, including movie title, showtime, and seat selection.

2. The user's digital ticket is displayed on the app's interface, confirming their successful purchase and providing them with easy access to their ticket when needed.

**2. Use Case: Refunding Tickets**

**User Story: As a user of Chayachobi, I want the option to refund my tickets under certain conditions, providing flexibility in case my plans change.**

**Confirmation:**
1. When initiating a ticket refund, the user needs to request the refund at least 12 hours before the movie starts.
2. Upon successful completion of the refund process, the user receives a notification confirming the cancellation of their ticket and the issuance of a refund, if applicable.

**3. Use Case: Seat Selection**
**User Story: As a moviegoer, I want the ability to select my preferred seats within the cinema auditorium when purchasing tickets through the Chayachobi app.**

**Confirmation:**
1. The app displays an interactive seating map for the chosen movie screening, allowing users to select seats based on availability.
2. After selecting seats, the app will ask for confirmation of the chosen seats before moving on to the payment stage.

**4. Use Case: Pre-booking Upcoming Movie Tickets**

**User Story: As a regular moviegoer, I want to pre-book tickets for future screenings through the Chayachobi app to ensure I don't miss out on anticipated movies.**

**Confirmation:**
1. The app allows me to view a calendar of upcoming movie releases and their respective showtimes.
2. After selecting a desired movie and showtime, I can proceed to pre-book tickets, with the option to choose specific seats if available.

**5. Use Case: Digital Ticket Access**

**User Story: As a user of Chayachobi, I expect to receive digital tickets for my purchased movie tickets for easy access on my smartphone.**

**Confirmation:**
1. Upon completing a ticket purchase or pre-booking, the app provides a digital ticket within the user's account.
2. The digital ticket includes essential details such as movie title, showtime, cinema location and seat numbers.

**6. Use Case: ​​Notification for Upcoming Movies**

**User Story: As a movie enthusiast, I want to receive notifications from the Chayachobi app about upcoming movie releases, special screenings, and promotions.**

**Confirmation:**
1. The app sends notifications to user's devices regarding upcoming movies based on their preferences and interests.
2. Users have the option to enable or disable notifications for different types of movie-related updates within the app settings.

**7. Use Case: Genre Preferences**

**User Story: As a user, I want to be able to indicate my interest in specific genres of movies within the Chayachobi app, so I can receive personalized recommendations for films that align with my preferences.**

**Confirmation:**
1. After selecting their preferred genres from a list provided by the app, the user receives a confirmation message acknowledging their genre preferences.
2. The user starts receiving notifications and movie recommendations aligned with their selected genres, indicating that the app has effectively saved and applied their preferences.

**8. Use Case: Customer Support**

**User Story: As a user of Chayachobi, I expect to have access to 24/7 customer support through the app in case I encounter any issues or have inquiries.**

**Confirmation:**
1. The user navigates to the app's customer support section and sees clear information about how to reach customer support representatives, including options for live chat, email, or phone support.
2. After reaching out to customer support through their preferred method, the user receives a timely response confirming receipt of their inquiry and providing assistance or resolution to their issue.

**9.User Case: User Ratings and Reviews**

**User Story: As a registered user of Chayachobi, I want to be able to rate and review movies I have watched so that I can share my opinions with others and make informed decisions about future movie selections.**

**Confirmation:**
1. Users can rate movies on a scale of 1 to 5 stars based on their viewing experience.
2. Users have the option to write detailed reviews sharing their thoughts and experiences about the movie.
3. The app displays the average rating and total number of reviews for each movie prominently in the movie details section.

**10.User Case: Wishlist**

**User Story: As a registered user of Chayachobi, I want to create and manage a wishlist of upcoming or desired movies so that I can keep track of them and receive notifications or updates when they become available for booking or screening.**

**Confirmation:**
1. Users can easily add movies to their wishlist from the movie details page or search results, using a simple and intuitive interface.
2. The wishlist functionality allows users to view their added movies, manage them by removing or marking as watched, and prioritize them based on their preferences.
3. Notifications are sent to users when movies in their wishlist become available for pre-booking or screening, ensuring timely updates and engagement with desired content.
## 3.2 Non Functional Requirements
**Performance Requirements:**
The system must not accumulate high numbers of users without any fault. Users must be able to signup as a new user to submit order and personalize his dashboard.

**Security Requirements:**
System will use secure database. System will use valid payment methods.

**Error Handling:**
OS must handle expected or non-expected errors in ways that prevent loss in information and long downtime period.