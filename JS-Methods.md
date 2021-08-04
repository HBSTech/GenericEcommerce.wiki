
# JS Method Overrides
As with any Javascript library, you can extend and overwrite elements within it.  If you desire to implement your own handling of certain aspects of the JavaScript libraries, you can replace the functions like this:

```javascript
// Imports
const addToCart = InitializeEcommerceService("AddToCart");
const checkout = InitializeEcommerceService("Checkout");
const shoppingCart = InitializeEcommerceService("ShoppingCart");
const ecommerceClass = InitializeEcommerceService("EcommerceClass");

// Override with a custom plea
shoppingCart.removeItem = function(event) {
        return __awaiter(this, void 0, void 0, function* () {
	        // Custom plea
			if(window.confirm("You don't really want to remove this item, do you?  I mean, it's a really cool item!")) {
			
	            return EcommerceClassRepo.ajax("/ShoppingCart/RemoveItem", {
	                method: "POST",
	                body: event.detail.ID.toString(),
	                headers: EcommerceClassRepo.getPostHeaders()
	            }).then((response) => {
	                return response.json();
	            }).then((json) => {
	                if (json.message) {
	                    document.body.dispatchEvent(EcommerceClassRepo.showAlertEvent(json.message));
	                }
	                return json.html;
	            }).catch((error) => {
	                document.body.dispatchEvent(EcommerceClassRepo.showAlertEvent(error.message));
	            });
            } else {
	            return null;
            }
        });
    }

```

Keep in mind it is probably better to leverage TypeScript than render the normal javascript like this.  In the repository there are the typescript definition files for each object and function so you can mimic them.