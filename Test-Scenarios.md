# Test Scenarios – ShopEase

## Registration
1. Register with valid mandatory details
2. Submit with all fields blank
3. Submit with missing name
4. Submit with missing email
5. Enter invalid email format
6. Enter password below minimum length
7. Password and confirm password mismatch
8. Register with an already-used email
9. Enter email with leading/trailing spaces
10. Verify registration confirmation

## Login and Access
1. Login with valid customer credentials
2. Login with incorrect password
3. Login with unregistered email
4. Submit login with blank fields
5. Verify password is masked
6. Logout from customer account
7. Open protected page after logout
8. Customer attempts to open admin page
9. Admin login redirects to admin dashboard
10. Customer login redirects to customer area

## Products and Search
1. Open product listing page
2. Open product details
3. Search exact product name
4. Search partial product name
5. Search with no matching product
6. Search using special characters
7. Filter products by category
8. Filter products by price
9. Sort price low to high
10. Verify out-of-stock indication

## Cart
1. Add one product to cart
2. Add multiple products to cart
3. Add same product more than once
4. Remove product from cart
5. Update product quantity
6. Set quantity to zero
7. Enter negative quantity
8. Enter non-numeric quantity
9. Verify cart count
10. Verify subtotal calculation
11. Refresh cart and verify persistence
12. Verify empty cart message

## Checkout and Orders
1. Checkout with non-empty cart
2. Checkout with empty cart
3. Submit checkout with required fields blank
4. Enter invalid shipping address
5. Verify order total
6. Complete payment using sandbox data
7. Handle declined sandbox payment
8. Prevent duplicate order on repeated click
9. Session expires during checkout
10. Verify order confirmation
11. Verify order in order history
12. Open order details

## Admin
1. Open admin dashboard
2. Add product with valid details
3. Save product with mandatory fields blank
4. Update product details
5. Delete product after confirmation
6. Cancel product deletion
7. Add product category
8. View all orders
9. Update order status
10. Customer attempts admin functions

## Profile and UI
1. View user profile
2. Update profile with valid details
3. Enter invalid email in profile
4. Submit profile with mandatory fields blank
5. Verify header navigation
6. Verify footer links
7. Browser back and forward navigation
8. Desktop layout check
9. Tablet layout check
10. Mobile layout check
11. Check text overlap and clipping
12. Check product images load

