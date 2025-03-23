## Table of Contents

## Description
There are a number of dynamic tags you can use in single product templates, or in Loop templates (such as Elementor Loop, or JetEngine listing)

## WooCommerce Dynamic tags

* Advanced Stock
* Advanced Sale Badge
* Advanced Price
* Advanced Product Category
* Cart Values
* Cart Tax Values
* Free Shipping Amount
* Product Height
* Product Lenght
* Product Shipping class
* Product Tabs
* Product Width
* Product Weight
* Product Attributes
* Purchased Badge
* Stock Quantity Extra
* Stock Quantity
* Special badge
* Featured badge
* Product Gallery Image
* Sale time
* Next Product / Previous Product
* Next Product Image / Previous Product image
* Variable price


## Advanced Stock

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

The special feature of this label is that it is displayed when the product is below a set stock level treshold.You can use the **{remainingstock}** macro to return how much stock is currently in stock.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/c99da0d8-0e02-4d85-9394-c0aeb84fd155)

## Advanced Sale Badge

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

This is a highly configurable badge dynamic tag that can handle 3 things differently, and you can use two extra macros.

You can display a text if the product is on sale, and use the macros **{sale_percentage}** and **{sale_number}**. These return the discount amount on a percentage or amount basis.

If you use **Woo membership** and the product membership is discounted, you can indicate this separately. If it is discounted by default, and Membership discount, then the Membership discount takes priority.

For variable products, it will look for the first discount value and display it

If the discount rate, comes out to 0, or the user could buy the product for free for some other reason, you can handle that in a separate setting.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/616598ec-e31a-452c-9904-54af00e8a384)

## Advanced Price

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

This dynamic tag is different in that it allows you to display both gross and net prices, handling both according to WooCommerce settings.

![image](https://github.com/user-attachments/assets/eec67c8f-b943-435e-a1b6-e0a275ee2e35)


## Advanced Product Category

**Usage**: Archive product pages, Shop page or anything else, except Single product templates and loop.

**Supported plugins:** WooCommerce

> [!IMPORTANT]
> Dont use in the Product Single template, or Product Loop

This label is different from the others. It does not return a specific product category, but a listing.

You can use it anywhere, or in the archive template, because you can set the internal Query to be based on the current Query or always return all values.

The output can be inline, or UL listing based. You can set term counters, linking, and to hide empty values, always show back to option, show back to shop, hide the default uncategorized category, and supporting multi-level display mode (only if the output is a list format)

If you use Curreny Query and the user reaches the last product level, by default nothing is displayed. But you can convert it to a Breadcumb type back to prev link. Here you can use a **{prev_cat}** macro that always returns the name of the category at the previous level.

![image](https://github.com/user-attachments/assets/3b764582-fbb1-4afb-ae7c-87b4746fe224)


## Cart Values

**Usage**: Anywhere on your site

**Supported plugins:** WooCommerce

> [!IMPORTANT]
> Please note that only page reloads can update the tag data, and not AJAX based.

Displays the contents of the basket of the current visitor (or user). You can choose what to return as a value, the name of the products, the price, or the number of items in the basket. If the shopping cart is empty, set to return nothing to display.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/d66c2180-65ef-4ded-a034-4262dc48bf28)

## Cart Tax Values

**Usage**: Anywhere on your site

**Supported plugins:** WooCommerce

This returns the tax amount of the cart.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/0f26c16c-9cea-49ed-81e7-eb50aa102fe7)


## Free Shipping Amount

**Usage**: Anywhere on your site
**Supported plugins:** WooCommerce

If you have set free shipping and added an amount limit, it will return the value of that limit.

## Product Height

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

Displays the height of the product if set

## Product Lenght

**Usage**: Product single template, or Loop
**Supported plugins:** WooCommerce

Displays the lenght of the product if set

## Product Shipping class

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

if the product has a delivery class set it will tell you which one

## Product Tabs

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce, WooCommerce Tab Manager

**Link:** https://woocommerce.com/products/woocommerce-tab-manager/

You can retrieve the default woocommerce data for two product tabs. If you are using the Skyverge **Tab manager** plugin, you can retrieve all the tabs created in it. Output format: title or content only

![image](https://github.com/user-attachments/assets/f56c69c4-d8c0-4c0d-a848-c2c6eeefcc23)


## Product Width

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

Displays the width of the product if set

## Product Weight 

**Usage**: Product single template, or Loop
**Supported plugins:** WooCommerce

Displays the weight of the product if set

## Product Attributes

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

This Dynamic tag can display attributes for a given product in several ways. 

Display all attributes or only specific ones. Attribute Label, or the value, or both. Display format. You can set all of these. The Dynamic tag gives you the option to display the attributes for the product in some format type: UL, OL, Inline. You can set to enable linkable, and now in the Label/value option you have a new shuffix option

![image](https://github.com/user-attachments/assets/3ffb9d5c-a484-4e7a-9751-b35f1becb56f)

## Purchased Badge

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

This allows you to display a text if the logged in user has already purchased the product at least once.

## Stock Quantity Extra

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

It can be useful in some cases. You can change what label should be displayed for in stock and out of stock (and of course the associated value). You can hide if the product is out of stock or if no stock management is enabled. 

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/9cfb72c2-c052-4f3a-98da-40bb019c7aa5)

## Stock Quantity

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

It only returns the stock count, but does not add whether I have stock or not. Useful for label calculations, as it only gives a number as a return value. You can use this dynamic tag in both text and number controls in Elementor.

## Special badge

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

This Dynamic tag gives you the opportunity to label products, for example if they are Featured, or because they are virtual, or downloadable, or if they are sold individually. You can use the default texts from the language translation, but you can also enter your own. If you don't want something to appear in any of the 4 options, you can exclude it.

Supported produt type:

* featured *(technically this is not a product type, it is recommended to use the cusotm text option)*
* sold_individually
* digital
* virtual
* external
* sale *(technically this is not a product type, it is recommended to use the cusotm text option)*
* Woo Subscriptions
* Woo Bundle

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/95d5c39a-363b-4eba-a484-ede4c888e6eb)

## Featured badge

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

Customizable text if the product is featured.

## Product Gallery Image

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

This is a special label for Image (media) items only. You can tag a single image from the product gallery, and you can set which one it should be (image index)
0 always means the first image, don't forget it.

Useful, for example, for widgets where you want to display a different image on hover, because you can set it to be the first image in the gallery, and then on hover the second image in the gallery (which will be indexed to 1) (for example, a flipbox widget)

If you enter too high an index number, or the product doesn't have a gallery set, you can set it to automatically replace with the product featured image


![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/56481eb7-8af4-4b0d-a590-bc52ff7f9726)

## Sale time

**Usage**: Product single template, or Loop

**Supported plugins:** WooCommerce

This dynamic tag will return the date when the product promotion ends. It can only be used for date widgets. For example, the Countdown widget.
The return date: day, hour, minute and second.

## Next Product / Previous Product

**Usage**: Product single template

You can use this tag to create previous and next product links, where you can return the name, link, or price of the next product next to the link (and the featured image in a separate tag.), and also the Previous product too. useful if you want to create your own next prev pagination inside your current product.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/8f533569-c72d-4ead-aed8-fd2d7b3672ca)
![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/fdd066b2-de08-4167-a65b-d0465d0ccb6f)

## Next Product Image / Previous Product image

**Usage**: Product single template

**Supported plugins:** WooCommerce

Show previous and next product featured image. Like the Next Product / Previous Product dynamic tags.

## Variable price

**Usage**: Product single template / Loop

**Supported plugins:** WooCommerce

With this label you can display the price of a product with a specific different formatting if it is a variation. It supports 3 formats, show the lowest price, the highest price or both. You can also set a separate separator for both.
With a switch you can set to show only if the product is variation

![image](https://github.com/user-attachments/assets/e343e38b-daa4-4c34-ae00-10b7f664feb0)

