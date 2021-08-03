# View Customization
A common customization point is the view rendering of the Generic Ecommerce.  The default implementation has it's views compiled in the projects Razor Class Library, meaning that you can't directly modify them, but you can replace them.

In MVC.net Core, if you create a local view file that matches the same location as a Razor Class Libraries' view, then the site will default to yours.  Thus, for any view you want to modify, you simply need to:

1. Find the path to the view you want to modify
2. Create a new view at that location with the same view name

## [Generic.Ecom.EcommerceOptions](https://github.com/HBSTech/GenericEcommerce/blob/master/EcommerceOptions.cs)
This class contains a static list of all the views that are used within the Generic Ecommerce.  This will help you identify the path you will need to place your view.  For example, if you wish to overwrite the `CartItemPartialView`, then you will need to create a new View at `~/EcommerceAreas/ShoppingCart/Views/_CartItem.cshtml`

**AddToCartView** - Default rendering of the Add to Cart Button, used by the AddToCart View Component
**CartView** - Main Shopping Cart Display, used on the Shopping Cart Page
**CartItemPartialView** - Individual rendering of a cart Item for the Shopping Cart Page
**CartTotalsPartialView** - Used for the Totals displayed in the Shopping Cart Page
**CartTillFreeShippingPartialView** - Display of the amount till free shipping on the Shopping Cart Page
**CheckoutView** - The main view of the single page Checkout.
**CheckoutCartPartialView** - Displays the cart items, summary, coupons and other information on the Checkout Page.
**PaymentGatewayView** - Currently not used.
**EccommerceMasterPage** - The location the Shopping Cart and Checkout use as their layout.  This view does not actually exist but is commonly where the layout is.
