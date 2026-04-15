# 🎮 Game Library REST API

## 📌 Description

This project is a simple REST API built with Spring Boot and Maven for managing a game collection.
The application stores data in memory (no database) and supports full CRUD operations.

It also includes a business rule:

* A game cannot be added if another game already exists with the same **title + platform** combination.

---

## ⚙️ Technologies Used

* Java
* Spring Boot
* Maven
* Spring Web

---

## ▶️ How to Run the Application

Make sure you have Java and Maven installed.

Run the application using:

```bash
./mvnw spring-boot:run
```

The API will start on:

```
http://localhost:8080
```

---

## 📡 API Endpoints

Base path: `/games`

| Method | Endpoint    | Description    |
| ------ | ----------- | -------------- |
| GET    | /games      | Get all games  |
| GET    | /games/{id} | Get game by ID |
| POST   | /games      | Add a new game |
| PUT    | /games/{id} | Update a game  |
| DELETE | /games/{id} | Delete a game  |

---

## 🧪 Example Requests

### ➤ Create a Game (POST)

```bash
curl -X POST http://localhost:8080/games \
-H "Content-Type: application/json" \
-d '{
  "title": "FIFA 24",
  "genre": "Sports",
  "platform": "PS5"
}'
```

---

### ➤ Get All Games (GET)

```bash
curl http://localhost:8080/games
```

---

### ➤ Get Game by ID (GET)

```bash
curl http://localhost:8080/games/1
```

---

### ➤ Update a Game (PUT)

```bash
curl -X PUT http://localhost:8080/games/1 \
-H "Content-Type: application/json" \
-d '{
  "title": "FIFA 25",
  "genre": "Sports",
  "platform": "PS5"
}'
```

---

### ➤ Delete a Game (DELETE)

```bash
curl -X DELETE http://localhost:8080/games/1
```

---

## ⚠️ Error Handling

* **400 Bad Request**

    * Duplicate game (same title + platform)
    * Invalid input

* **404 Not Found**

    * Game does not exist

* **201 Created**

    * Game successfully added

* **204 No Content**

    * Game successfully deleted

---

## 📂 GitHub Repository

Upload this project to GitHub and include:

* All source code
* This README.md file

---

## ✅ Notes

* Data is stored in memory and will reset when the application restarts.
* IDs are auto-incremented within the application.
