# User Stories

## Users

### **Sign Up**
- **Scenario:** As an unregistered user, I want to register using a form.
  - **Given:** I'm on the `/signup` page.
    - **Then:** I should provide my email, username, and password in a structured form.
    - **Then:** After successful registration, I should be logged in automatically.
  - **Given:** I provide invalid data.
    - **Then:** The system should display validation errors and retain all correct fields, except the password.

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
- **Scenario:** As an authenticated user, I want to review products.
  - **Given:** I'm on the `/products/:productId` page.
    - **Then:** I should be able to compose a review and submit it.
    - **Then:** I should see a visual confirmation upon successful submission.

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

## Shopping Cart

### **View Cart Contents**
- **Scenario:** As a user, I want to view all products in my shopping cart.
  - **Given:** I am on the `/users/carts/:cartId` page.
    - **Then:** I should see a list of all products I've added to my cart, with their details.

### **Add Products to Cart**
- **Scenario:** As a user, I want to add products to my shopping cart.
  - **Given:** I am viewing a product.
    - **Then:** There should be a clear option to add this product to my cart.
  - **Given:** I've added a product to my cart.
    - **Then:** I should see a visual confirmation of the addition.

### **Remove Products from Cart**
- **Scenario:** As a user, I want to remove products from my shopping cart.
  - **Given:** I am on the `/users/carts/:cartId` page.
    - **Then:** Next to each product in my cart, there should be an option to remove it.
  - **Given:** I choose to remove a product from my cart.
    - **Then:** The product should be removed, and I should receive visual feedback on the successful removal.

### **Complete Transaction**
- **Scenario:** As a user, I want to complete a transaction and purchase the products in my shopping cart.
  - **Given:** I am on the `/users/carts/:cartId` page.
    - **Then:** I should see an option to "Complete Purchase" or a similar call to action.
  - **Given:** I choose to complete the purchase.
    - **Then:** I should be prompted to provide payment and delivery details.
  - **Given:** I have provided necessary details and confirmed the transaction.
    - **Then:** I should receive a visual confirmation of the successful transaction and be shown a summary of my purchase.

## Favorites

### **View Favorite Products**
- **Scenario:** As a user, I want to view all my favorite products.
  - **Given:** I am on the `/users/:userId/favorites` page.
    - **Then:** I should see a list of all products I've marked as favorites.

### **Favorite a Product**
- **Scenario:** As a user, I want to add products to my favorites.
  - **Given:** I am viewing a product.
    - **Then:** There should be a clear option to mark this product as a favorite.
  - **Given:** I've marked a product as a favorite.
    - **Then:** The product should appear in my favorites list when I visit the `/users/:userId/favorites` page.

### **Remove Products from Favorites**
- **Scenario:** As a user, I want to remove products from my favorites.
  - **Given:** I am on the `/users/:userId/favorites` page.
    - **Then:** Next to each favorite product, there should be an option to remove it from my favorites.
  - **Given:** I choose to remove a product from my favorites.
    - **Then:** The product should be removed, and I should receive visual feedback on the successful removal.
