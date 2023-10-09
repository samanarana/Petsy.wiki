# User Stories

## Users

### **Sign Up**
- **Scenario:** As an unregistered user, I want to sign up for the website using a registration form.
  - **Given:** I am on the `/signup` page.
    - **Then:** I expect to provide my email, username, and password via a well-organized form.
    - **Then:** Upon successful registration, the site should automatically log me in.
  - **Given:** I provide incorrect data.
    - **Then:** The site should highlight the validation issues while retaining the valid information, excluding my password.

### **Log In**
- **Scenario:** As a registered user, I want to log in using my credentials.
  - **Given:** I am on the `/login` page.
    - **Then:** I expect to input my email and password through an intuitive form.
    - **Then:** Upon successful login, I should gain immediate access to the site.
  - **Given:** I provide incorrect login data.
    - **Then:** The site should notify me of the errors while preserving the correct input, apart from my password.

### **Demo User**
- **Scenario:** As an unregistered user, I want an easily accessible "Demo User" button.
  - **Given:** I am on the `/signup` or `/login` pages.
    - **Then:** The "Demo User" option should grant me regular user access.

### **Log Out**
- **Scenario:** As an authenticated user, I want a conspicuous logout option.
  - **Given:** I am on any site page.
    - **Then:** Logging out should redirect me to a recent activity display page.

## Products

### **Create Products**
- **Scenario:** As an authenticated user, I want to list new products.
  - **Given:** I am on the `/new-product` page.
    - **Then:** I should be able to define and submit a new product listing.

### **View Products**
- **Scenario:** As any user, I want to browse products.
  - **Given:** I am on the `/products` page.
    - **Then:** Products should be displayed in logical categories.
  - **Given:** I am on the `/products/:id` page.
    - **Then:** I should view detailed product specifications and its reviews.

### **Update Products**
- **Scenario:** As an authenticated user, I want to modify product listings.
  - **Given:** I am on the `/products/:id` or `/users/:id/products` pages.
    - **Then:** An "Edit" option should facilitate product updates.

### **Delete Products**
- **Scenario:** As an authenticated user, I want to remove product listings.
  - **Given:** I am on the `/products/:id` or `/users/:id/products` pages.
    - **Then:** A "Delete" option should permanently eliminate my product listing.

## Reviews

### **Create Reviews**
- **Scenario:** As an authenticated user, I want to post product reviews.
  - **Given:** I am on the `/products/:productId` page.
    - **Then:** I should be able to compose and submit product feedback.

### **View Reviews**
- **Scenario:** As any user, I want to read recent product reviews.
  - **Given:** I am on the `/products/:productId` page.
    - **Then:** The most current reviews should be displayed.
    - **Then:** Specific review content and any seller responses should be visible.

### **Update Reviews**
- **Scenario:** As an authenticated user, I want to edit my reviews.
  - **Given:** I am on the `/users/reviews` or `/products/:productId` pages.
    - **Then:** An "Edit" option should allow me to modify reviews.

### **Delete Reviews**
- **Scenario:** As an authenticated user, I want to remove my reviews.
  - **Given:** I am on the `/users/reviews` or `/products/:productId` pages.
    - **Then:** A "Delete" option should let me permanently erase a review.
