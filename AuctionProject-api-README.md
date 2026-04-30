# 🏷️ AuctionService — Backend API

A RESTful backend for an online auction/bidding platform, built with Java and Spring Boot. Users can list items, place bids in real time, and manage auctions end-to-end.

---

## 🚀 Features

- User registration and authentication
- Create, update, and close auction listings
- Real-time bid placement and validation
- Auction history and winner determination
- RESTful API tested with Postman

---

## 🛠️ Tech Stack

| Layer       | Technology          |
|-------------|---------------------|
| Language    | Java                |
| Framework   | Spring Boot         |
| Database    | MySQL / PostgreSQL  |
| API Testing | Postman             |

---

## 📁 Project Structure

```
eecs4413-api/
├── src/
│   ├── main/
│   │   ├── java/         # Application source code
│   │   └── resources/    # Config files (application.properties)
│   └── test/             # Unit and integration tests
├── pom.xml               # Maven dependencies
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

- Java 17+
- Maven
- MySQL or PostgreSQL running locally

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/HarjapR02/eecs4413-api.git
   cd eecs4413-api
   ```

2. **Configure the database**

   Edit `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/auctiondb
   spring.datasource.username=YOUR_DB_USER
   spring.datasource.password=YOUR_DB_PASSWORD
   ```

3. **Build and run**
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

4. The API will be available at `http://localhost:8080`

---

## 📬 API Testing

A Postman collection is included at the root of this repository:
`AuctionService API Test Suite.postman_collection.json`

Import it into [Postman](https://www.postman.com/) to explore and test all available endpoints.

---

## 📄 License

This project was developed as part of an academic course (EECS 4413). Feel free to explore the code.
