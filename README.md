# Shop.me – E-Commerce Website

**Shop.me** is a frontend-focused e-commerce website developed as part of an academic group project for the Web Design Technologies (WDT) course. The project demonstrates the design and implementation of an online shopping interface using HTML, CSS and JavaScript.

The website provides a shopping-oriented user experience with product browsing, category navigation, product details, shopping cart and checkout interfaces, and an order confirmation flow. It also incorporates interactive frontend components and a chatbot integration.

**Live Demo:** https://shopyme.netlify.app/  
**GitHub Repository:** https://github.com/KaziAfrozAlam/Shop.me--An-E-commerce-Website

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Website Pages](#website-pages)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [External Integrations](#external-integrations)
- [How the Website Works](#how-the-website-works)
- [Individual Contributions](#individual-contributions)
- [Team Members](#team-members)
- [Limitations and Future Improvements](#limitations-and-future-improvements)
- [Learning Outcomes](#learning-outcomes)
- [License](#license)

---

## Project Overview

Shop.me is an academic web development project designed to demonstrate the fundamental concepts of building an e-commerce website.

The application brings together multiple shopping-related interfaces, including a homepage, product categories, individual product pages, shopping cart, checkout and order confirmation.

The primary focus of the project was to develop an accessible and user-friendly interface while applying frontend development concepts such as page structuring, styling, JavaScript-based interactions, navigation and integration of third-party services.

## Objectives

- Develop a multi-page e-commerce website using core web technologies.
- Design a user-friendly interface for browsing products and categories.
- Implement interactive elements to improve the shopping experience.
- Create shopping cart, checkout and order confirmation interfaces.
- Explore third-party integrations, including chatbot functionality.
- Gain practical experience in collaborative web development.

## Features

### 1. Homepage and Navigation
- E-commerce homepage with shopping-oriented content.
- Navigation menus for accessing different sections.
- Interactive navigation and mobile menu functionality.
- Product and promotional content sections.

### 2. Product Browsing
- Product category browsing interface.
- Individual product detail pages.
- Product and promotional content presentation.
- Image sliders for displaying product-related content.

### 3. Shopping Cart and Checkout
- Shopping cart interface.
- Checkout page interface.
- Order-related workflow and confirmation page.
- Demonstration of order-related data handling through an external API.

### 4. Interactive Components
- JavaScript-based navigation interactions.
- Search interface interactions.
- Dropdown and submenu functionality.
- Image sliders using Swiper.js.
- Modal and mini-cart interface interactions.

### 5. Chatbot Integration
- Integration of a Tidio chatbot to provide an interactive website assistance experience.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Structuring website pages and content |
| CSS3 | Styling, layouts and visual presentation |
| JavaScript | Frontend interactions and dynamic behaviour |
| Swiper.js | Image sliders and carousel functionality |
| Bootstrap | Referenced frontend framework dependency |
| Remix Icon | Interface icons |
| Tidio | Chatbot integration |
| MockAPI | Demonstration of order-related API operations |

## Website Pages

The project contains multiple pages representing different parts of an online shopping experience.

| Page | Description |
|---|---|
| `index.html` | Main homepage |
| `page-category.html` | Product category browsing |
| `page-single.html` | Individual product details |
| `page-cart.html` | Shopping cart interface |
| `page-checkout.html` | Checkout interface |
| `page-offer.html` | Offers and promotional content |
| `orderplaced.html` | Order confirmation page |
| `account.html` | Account-related interface |

## Project Structure

The following is a high-level overview of the repository structure:

```text
Shop.me--An-E-commerce-Website/
│
├── assets/                         # Website assets
├── Shop.me like login page/        # Login-related pages and resources
│
├── index.html                      # Homepage
├── header.html                     # Header component
├── account.html                    # Account interface
├── account.css                     # Account page styling
│
├── page-category.html              # Category page
├── page-single.html                # Product details page
├── page-cart.html                  # Shopping cart
├── page-checkout.html              # Checkout page
├── page-offer.html                 # Offers page
│
├── orderplaced.html                # Order confirmation page
├── orderplaced.css                 # Order confirmation styling
├── orderplaced.js                  # Order-related JavaScript
│
├── style.css                       # Main stylesheet
├── script.js                       # Frontend interactions
├── beauty.html                     # Additional website page
├── beauty.css                      # Related styling
│
├── website chatbot javascript.txt  # Chatbot integration reference
├── package.json                    # Project dependency information
├── package-lock.json               # Dependency lock file
├── LICENSE                         # License information
└── README.md                       # Project documentation
```

*Note: This is a high-level file overview. Some supporting files and assets may be omitted for readability.*

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

- A modern web browser (Google Chrome, Firefox, Microsoft Edge, etc.).
- Visual Studio Code or another code editor.
- Git installed on your system.
- Visual Studio Code Live Server extension (recommended).

### 1. Clone the Repository

```bash
git clone https://github.com/KaziAfrozAlam/Shop.me--An-E-commerce-Website.git
```

### 2. Navigate to the Project Directory

```bash
cd Shop.me--An-E-commerce-Website
```

### 3. Open the Project

Open the cloned folder in Visual Studio Code.

### 4. Run the Website

Open `index.html` directly in your browser, or use the Live Server extension in Visual Studio Code.

**Using Live Server:**

1. Open the project folder in Visual Studio Code.
2. Locate `index.html`.
3. Right-click the file.
4. Select **Open with Live Server**.
5. The website will open in your default browser.

*Note: This project does not currently provide a documented backend server or build command. Some integrations may require an internet connection.*

## External Integrations

### Tidio Chatbot

The project includes a Tidio chatbot integration to provide website visitors with an interactive assistance interface.

### MockAPI

The order-related JavaScript implementation uses MockAPI for demonstration of API-based order data operations.

These integrations demonstrate how external services can be incorporated into a frontend web application.

## How the Website Works

The website is organised around a typical online shopping journey:

1. **Browse:** Visitors access the homepage and explore product categories.
2. **View Products:** Visitors navigate to individual product pages.
3. **Shopping Cart:** Visitors access the cart interface.
4. **Checkout:** Visitors proceed to the checkout interface.
5. **Order Confirmation:** The website provides an order confirmation page as part of the demonstration workflow.

The project combines HTML page structures, CSS styling and JavaScript interactions to create this multi-page experience.

## Individual Contributions

This was a collaborative academic project completed by a team of four members.

**My Contribution – Kazi Afroz Alam**

My primary contributions focused on the homepage, website navigation and product browsing experience, along with testing and debugging activities.

**Homepage Development**: Contributed to developing the homepage and its frontend presentation.

**Navigation**: Worked on website navigation to help users access different sections of the e-commerce platform.

**Product Browsing**: Contributed to product browsing, including product and category-related interfaces.

**Testing and Debugging**: Tested website functionality, identified issues and assisted in debugging to improve the overall user experience.

**Team Collaboration**

The project involved collaborative planning, development and coordination among all three team members. Responsibilities were shared across different website interfaces and functionalities.

## Team Members

The project was developed collaboratively by:

- **Kazi Afroz Alam**
- **Jithin J Nair**
- **Jeffrey John**

## Limitations and Future Improvements

The current project primarily focuses on frontend development and demonstrates the core interfaces of an e-commerce website.

Potential areas for further development include:

- Implementing a dedicated backend with a structured database.
- Developing secure user registration and authentication.
- Integrating a secure payment gateway.
- Implementing persistent shopping cart functionality.
- Improving product search, filtering and sorting.
- Adding comprehensive order management.
- Improving validation, error handling and accessibility.
- Replacing demonstration API services with a production backend.

## Learning Outcomes

Through this project, the team gained practical experience in:

- Developing multi-page websites using HTML5 and CSS3.
- Implementing interactive functionality using JavaScript.
- Designing user interfaces for an e-commerce application.
- Working with external JavaScript libraries and third-party integrations.
- Understanding the structure of shopping cart and checkout workflows.
- Collaborating on a shared web development project.
- Organising and maintaining a GitHub project repository.

## License

Refer to the [LICENSE](LICENSE) file in this repository for licensing information.

---

**Developed as an academic group project for the Web Design Technologies (WDT) course.**
