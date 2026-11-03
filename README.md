# Carly

Carly is a car rental system. Customers use a mobile app to find and book cars, and staff manage cars, bookings and users in an admin web app. Carly also works with partner systems: customers can book flats from Flatly in the same app, and Parkly can book Carly's cars through the API.

It is the final project for the course *Programming Multilayered and Mobile Apps Based on React* at Warsaw University of Technology.

## Parts of the project

- **`backend/`**: REST API written in Java with Spring Boot and a MySQL database. It handles users, cars, car images, bookings, and the connection to the Flatly and Parkly partner systems. API docs are available in Swagger UI when the backend is running.
- **`web/`**: admin web app built with React, TypeScript and Vite. Staff can manage cars, bookings and users, and see bookings made by partners.
- **`mobile/`**: customer mobile app built with React Native and Expo. Users can search for cars by dates and filters, book them, see their bookings, save favorite cars, and book flats from Flatly.
- **`Scripts/`**: database schema and the course project documents.

## Team

Oleh Shuptar, Vasili Vushau, Stanisław Zieliński, Wojciech Sendek
