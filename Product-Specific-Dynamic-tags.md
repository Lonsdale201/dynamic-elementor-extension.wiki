## Table of Contents

## Description
There are a number of dynamic tags you can use in single product templates, or in Loop templates (such as Elementor Loop, or JetEngine listing)

## Advanced Stock

**Usage**: Product single template, or Loop

The special feature of this label is that it is displayed when the product is below a set stock level treshold.You can use the **{remainingstock}** macro to return how much stock is currently in stock.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/c99da0d8-0e02-4d85-9394-c0aeb84fd155)

## Advanced Sale Badge

**Usage**: Product single template, or Loop

This is a highly configurable badge dynamic tag that can handle 3 things differently, and you can use two extra macros.

You can display a text if the product is on sale, and use the macros **{sale_percentage}** and **{sale_number}**. These return the discount amount on a percentage or amount basis.

If you use **Woo membership** and the product membership is discounted, you can indicate this separately. If it is discounted by default, and Membership discount, then the Membership discount takes priority.

For variable products, it will look for the first discount value and display it

If the discount rate, comes out to 0, or the user could buy the product for free for some other reason, you can handle that in a separate setting.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/616598ec-e31a-452c-9904-54af00e8a384)

## Advanced Product Category

**Usage**: Archive product pages, Shop page or anything else, except Single product templates and loop.

> [!IMPORTANT]
> Dont use in the Product Single template, or Product Loop

This label is different from the others. It does not return a specific product category, but a listing.

You can use it anywhere, or in the archive template, because you can set the internal Query to be based on the current Query or always return all values.

The output can be inline, or UL listing based. You can set term counters, linking, and to hide empty values.

If you use Curreny Query and the user reaches the last product level, by default nothing is displayed. But you can convert it to a Breadcumb type back to prev link. Here you can use a **{prev_cat}** macro that always returns the name of the category at the previous level.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/fe517941-136e-4e65-b3c1-1e4c448a395e)

## Cart Values

**Usage**: Anywhere on your site

> [!IMPORTANT]
> Please note that only page reloads can update the tag data, and not AJAX based.

Displays the contents of the basket of the current visitor (or user). You can choose what to return as a value, the name of the products, the price, or the number of items in the basket. If the shopping cart is empty, set to return nothing to display.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/d66c2180-65ef-4ded-a034-4262dc48bf28)

## Cart Tax Values

**Usage**: Anywhere on your site

This returns the tax amount of the cart.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/0f26c16c-9cea-49ed-81e7-eb50aa102fe7)


## Free Shipping Amount

**Usage**: Anywhere on your site

If you have set free shipping and added an amount limit, it will return the value of that limit.

## Product Height

**Usage**: Product single template, or Loop

Displays the height of the product if set

## Product Lenght

Displays the lenght of the product if set

## Product Shipping class

if the product has a delivery class set it will tell you which one

## Product Width

Displays the width of the product if set

## Product Weight 

Displays the weight of the product if set

## Product Attributes

This Dynamic tag can display attributes for a given product in several ways. 

Display all attributes or only specific ones. Attribute Label, or the value, or both. Display format. You can set all of these. The Dynamic tag gives you the option to display the attributes for the product in some format type: UL, OL, Inline

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/d982a1bf-9c67-46af-82cc-14022de0ae20)

## Purchased Badge

This allows you to display a text if the logged in user has already purchased the product at least once.