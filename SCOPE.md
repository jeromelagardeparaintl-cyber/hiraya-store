SCOPE 

Required features:
- Browse products without logging in (category filter and name search)
- Quantity and add to cart
- Registration
- Login page (admin / user)
- My Orders
- Inventory update (add product, edit stock)
-	Stock sales (stock decreases automatically after each order) 
-	Dashboard (orders, status updates, basic totals)
- Print receipt
-	Payment record (in-store payment method)

Exclusions (not now):
- Online payment gateway integration
- Real-time delivery tracking
- Automated notifications
- Mobile application development
- Advanced sales analytics and reporting
- Delivery address collection and shipping fee calculation
- Order cancellation, refunds, and returns
- Password reset and profile editing for customers
- Product photo uploads
- Discount codes, product reviews, and wishlists
- Different administrator permission levels
- Multiple languages and live exchange rates 

Feature |  Story ID | Acceptance condition |
|:---|:---|:---|
Browse products |  US-1 | Given I am a visitor, When I open the shop homepage, Then available perfumes are displayed without requiring login. |
Category filter |  US-2 | Given the product catalog is displayed, When I select a perfume category, then only perfumes under that category are shown |
Product search  |  US-3 | Given the product catalog is displayed, When I search for a perfume by name, Then matching products are displayed |
Add to cart  |  US-4 | Given I am viewing a product, When I click Add to Cart, Then the selected product is added to my cart.  |
Change quantity |  US-5 | Given my cart contains products, when I change a product's quantity, then the cart updates the quantity and total price. |
Customer registration and login  |  US-6 | Given I do not have an account, When I register and log in, then I can proceed to place an order. |
My Orders  |  US-7 | Given I am logged in and have placed an order, When I open My Orders, Then my orders and their current statuses are displayed. |
Add new product  |  US-8 | Given I am logged in as an admin, When I add a product with its name, price, and stock, Then the product is saved in the catalog.  |
Admin login |  US-9 | Given I am on the admin login page, When I enter valid credentials, Then I am redirected to the admin dashboard. |
Order management  |  US-10 | Given customer orders are available, When I update an order's status, Then the system saves and displays the new status. |
Stock management  |  US-11 | Given products have available stock, When an order is successfully placed or the admin adjusts stock, Then the inventory is updated accordingly. |
Print receipt  |  US-12 | Given an order has been recorded, When I click Print Receipt, Then a printable receipt containing the purchase details is generated. |
In-store payment record  |  US-13 | Given I am recording an in-store sale, When I select and save the payment method, Then the payment method is recorded with the transaction. |








