## Table of Contents

## Description
There are a number of dynamic tags you can use in single product templates, or in Loop templates (such as Elementor Loop, or JetEngine listing)

## Advanced Stock

The special feature of this label is that it is displayed when the product is below a set stock level treshold.You can use the **{remainingstock}** macro to return how much stock is currently in stock.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/c99da0d8-0e02-4d85-9394-c0aeb84fd155)

## Advanced Sale Badge

This is a highly configurable badge dynamic tag that can handle 3 things differently, and you can use two extra macros.

You can display a text if the product is on sale, and use the macros **{sale_percentage}** and **{sale_number}**. These return the discount amount on a percentage or amount basis.

If you use **Woo membership** and the product membership is discounted, you can indicate this separately. If it is discounted by default, and Membership discount, then the Membership discount takes priority.

For variable products, it will look for the first discount value and display it

If the discount rate, comes out to 0, or the user could buy the product for free for some other reason, you can handle that in a separate setting.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/616598ec-e31a-452c-9904-54af00e8a384)

## Advanced Product Category

> [!IMPORTANT]
> Dont use in the Product Single template, or Product Loop

This label is different from the others. It does not return a specific product category, but a listing.

You can use it anywhere, or in the archive template, because you can set the internal Query to be based on the current Query or always return all values.

The output can be inline, or UL listing based. You can set term counters, linking, and to hide empty values.

If you use Curreny Query and the user reaches the last product level, by default nothing is displayed. But you can convert it to a Breadcumb type back to prev link. Here you can use a **{prev_cat}** macro that always returns the name of the category at the previous level.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/fe517941-136e-4e65-b3c1-1e4c448a395e)

## Cart Values

> [!IMPORTANT]
> Please note that only page reloads can update the tag data, and not AJAX based.

Displays the contents of the basket of the current visitor (or user). You can choose what to return as a value, the name of the products, the price, or the number of items in the basket. If the shopping cart is empty, set to return nothing to display.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/d66c2180-65ef-4ded-a034-4262dc48bf28)

