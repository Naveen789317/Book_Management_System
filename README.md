# 📚 AI-Powered Library & Book Management System

A full-stack Java web application built with **Servlets, JSP, JDBC, and MySQL** that combines complete library and bookstore inventory management, user shopping cart & order workflows, and integrated **AI-powered capabilities** (Smart Search, Personalized Recommendations, and an interactive ChatBot).

---

## 🚀 Key Features

### 🤖 AI-Powered Capabilities (`AIService`)
- **AI ChatBot (`ChatBotServlet`):** Interactive assistant that answers user questions, recommends titles, and helps navigate the library catalog.
- **Smart Search (`SmartSearchServlet`):** Context-aware search across the book catalog beyond standard keyword matching.
- **Book Recommendations (`RecommendationServlet`):** Suggests relevant books tailored to user interests and catalog data.

### 🛒 User & Storefront Features
- **Authentication & Sessions:** User registration (`signup.jsp`), login (`login.jsp`), and secure logout (`LogoutServlet`).
- **Book Catalog (`index.jsp`, `ListBooksServlet`):** Clean, responsive storefront displaying available books.
- **Shopping Cart (`cart.jsp`, `AddToCartServlet`, `CartServlet`):** Add books to cart, review selected items, and manage quantities.
- **Order History (`orders.jsp`, `OrderServlet`):** Place orders from the cart and track past purchases.

### 🛠️ Admin & Inventory Management
- **Admin Dashboard (`admin.jsp`):** Centralized control panel for managing library operations.
- **Complete Book CRUD:**
  - **Add Book (`addBook.jsp`, `AddBookServlet`):** Add new books to the catalog.
  - **View & Manage Inventory (`manageBooks.jsp`):** Oversee all books in a structured table.
  - **Edit Book (`editBook.jsp`, `UpdateBookServlet`):** Update existing book details, pricing, and availability.
  - **Delete Book (`DeleteBookServlet`):** Remove outdated or unavailable books from the database.

---

## 🛠️ Tech Stack

- **Backend:** Java, Java Servlets (`servlet-api`), JSP (JavaServer Pages)
- **Database & Connectivity:** MySQL, JDBC (`mysql-connector-j-26.7.0`)
- **Architecture:** MVC (Model-View-Controller) with DAO (Data Access Object) Pattern
- **Frontend:** HTML5, CSS3, JavaScript (embedded in JSP pages)
- **Server & IDE:** Apache Tomcat 9+, Eclipse IDE (Dynamic Web Project)

---

## 📂 Project Structure

```text
DC_Library_Management/
├── database/
│   └── library.sql                     # MySQL database schema & initial seed data
├── src/
│   └── main/
│       ├── java/
│       │   └── com/library/
│       │       ├── dao/                # Data Access Objects (JDBC operations)
│       │       │   ├── BookDAO.java
│       │       │   ├── CartDAO.java
│       │       │   ├── OrderDAO.java
│       │       │   └── UserDAO.java
│       │       ├── model/              # JavaBeans / Entity Models
│       │       │   ├── Book.java
│       │       │   ├── CartItem.java
│       │       │   ├── Order.java
│       │       │   └── User.java
│       │       ├── servlet/            # HTTP Request Controllers
│       │       │   ├── AddBookServlet.java
│       │       │   ├── AddToCartServlet.java
│       │       │   ├── CartServlet.java
│       │       │   ├── ChatBotServlet.java
│       │       │   ├── DeleteBookServlet.java
│       │       │   ├── ListBooksServlet.java
│       │       │   ├── LoginServlet.java
│       │       │   ├── LogoutServlet.java
│       │       │   ├── OrderServlet.java
│       │       │   ├── RecommendationServlet.java
│       │       │   ├── SignupServlet.java
│       │       │   ├── SmartSearchServlet.java
│       │       │   └── UpdateBookServlet.java
│       │       └── util/               # Utility & AI Integration Classes
│       │           ├── AIService.java
│       │           └── DBConnection.java
│       └── webapp/
│           ├── WEB-INF/
│           │   ├── lib/
│           │   │   ├── mysql-connector-j-26.7.0.jar
│           │   │   └── servlet-api.jar
│           │   └── web.xml             # Deployment descriptor
│           ├── addBook.jsp             # Add new book form (Admin)
│           ├── admin.jsp               # Admin dashboard
│           ├── cart.jsp                # User shopping cart
│           ├── editBook.jsp            # Edit book details (Admin)
│           ├── index.jsp               # Home / Book storefront
│           ├── login.jsp               # User login page
│           ├── manageBooks.jsp         # Inventory management table (Admin)
│           ├── orders.jsp              # User order history
│           └── signup.jsp              # User registration page
└── README.md
