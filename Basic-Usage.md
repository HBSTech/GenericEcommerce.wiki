# Basic Usage
The principle behind the Generic Ecommerce is to have a simple client-side driven Ecommerce interface, with generalized Interface and APIs, driven by Kentico Xperience's API.  


## Adding an Add to Cart

You can add the "Add to Cart" through the below View Component:

``` csharp
@*This is an example that will add a sku with a custom field of a color to the cart.  In order to just use as normal, remove the CustomerFields property from the AddToCartViewModel.*@ 

@await Component.InvokeAsync("Generic.Ecom.AddToCart", new AddToCartViewModel() { Quantity = 1, SKUGUID = Model.Page.SKUProduct.SKUGUID, CustomFields = new Dictionary<string, object>() { { "color", "red" } } } )
```