## Table of Contents

## Description
Customer specific tags are tags that retrieve certain information about a logged in user. You can use most tags anywhere, but they always return empty if the visitor is not logged in.

## Customer Details

**Usage**: Anywhere on your site

This tag retrieves Woocommerce values specific to the currently logged in user, billing and shipping addresses (city, phone number, company email, etc.) It retrieves the data that is saved in the user's profile.

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/a3061358-1dce-49b5-93e1-166c02f0c63b)

## Completed Order

**Usage**: Anywhere on your site

Returns the number of all completed orders of the current user. It only returns a number.

## Purchased Products

**Usage**: Anywhere on your site

This returns a list of all products purchased at least once by that current user. Product name or ID output. If you are retrieving product names, you can also specify a linking option and whether to take you to the product page or to the order page (myaccount)

![image](https://github.com/Lonsdale201/dynamic-elementor-extension/assets/23199033/599bc74a-3771-407b-8b3c-39fc3cb615e8)

## Total spent

**Usage**: Anywhere on your site

Returns how much the user has spent on the webshop so far. It uses wc *get_total_spent*.


