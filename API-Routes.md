# API Routes

## Auth/Users

### **Login**
- `GET /login`: Display the login page.
- `POST /login`: Submit login credentials and authenticate the user.

### **Sign Up**
- `GET /signup`: Display the sign-up page.
- `POST /signup`: Submit new user data and register the user.

### **Demo Account** (Optional)
- `POST /demo-login`: Authenticate and log in as a demo user.

## Products

### **View Products**
- `GET /products`: Retrieve a list of all products.
- `GET /products/:id`: Retrieve details for a specific product.

### **Manage Products** (For Authenticated Users)
- `POST /products`: Add a new product.
- `PUT /products/:id`: Update details of a specific product.
- `DELETE /products/:id`: Delete a specific product.

## Reviews

### **View Reviews**
- `GET /products/:productId/reviews`: Retrieve reviews for a specific product.

### **Manage Reviews** (For Authenticated Users)
- `POST /products/:productId/reviews`: Add a review for a specific product.
- `PUT /reviews/:reviewId`: Update a specific review.
- `DELETE /reviews/:reviewId`: Delete a specific review.

## Shopping Cart

### **View Cart** (For Authenticated Users)
- `GET /users/:userId/cart`: Retrieve all products in the user's cart.

### **Manage Cart** (For Authenticated Users)
- `POST /cart`: Add a product to the cart.
- `DELETE /cart/:productId`: Remove a product from the cart.
- `POST /cart/transaction`: Complete a purchase transaction.

## Favorites

### **View Favorites** (For Authenticated Users)
- `GET /users/:userId/favorites`: Retrieve all favorite products of a user.

### **Manage Favorites** (For Authenticated Users)
- `POST /favorites`: Mark a product as favorite.
- `DELETE /favorites/:productId`: Remove a product from favorites.
