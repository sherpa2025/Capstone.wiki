
![DB Schema](https://github.com/sherpa2025/Capstone/assets/79430796/d56ed68e-3715-465d-82af-09875abcbd88)

# Identity Domain:
- **users:** Stores information about users, including their roles. Related to credentials table through the user_id foreign key.
- **credentials:** Stores hashed passwords and salts for user authentication. Related to the users table through the user_id foreign key.

# Catalog Domain:
- **categories:** Stores information about product categories. A category can have a parent category, creating a hierarchical relationship. It's related to itself through the parent_category foreign key.
- **products:** Stores information about products. Each product belongs to a category. Related to the categories table through the category_id foreign key.
- **reviews:** Stores reviews given by users for products. Each review is related to a user and a product.

# Cart Domain:
- **carts:** Stores information about shopping carts. Each cart is related to a user who created it. A cart can have multiple cart items. It's related to the users table through the created_by foreign key.
- **cart_items:** Stores information about items in a cart. Each cart item is related to a product and a cart.

# Order Domain:
- **orders:** Stores information about orders placed by users. Each order is related to a user. It has a one-to-many relationship with order_lines.
- **order_lines:** Stores information about individual lines/items within an order. Each order line is related to a product and an order.

# Relationships and Join Tables:

- One-to-One: Each user can have only one set of credentials. (users.id -> credentials.user_id)
- Many-to-One: Each review is authored by one user. (users.id -> reviews.user_id)
- Many-to-One: Each review is for one product. (products.id -> reviews.product_id)
- One-to-Many: Each cart can have multiple cart items. (carts.id -> cart_items.cart_id)
- Many-to-One: Each cart item corresponds to one product. (products.id -> cart_items.product_id)
- Many-to-One: Each order is placed by one user. (users.id -> orders.user_id)

- **product_categories:** This is the join table that establishes the many-to-many relationship between products and categories. Each record in this table represents a link between a product and a category. It contains foreign keys referencing both the products and categories tables.

