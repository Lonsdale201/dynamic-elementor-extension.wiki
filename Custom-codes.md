**Advanced Product Category** Dynamic tag formatting tips

If you are using the **Advanced Product Category** tag and want to display the elements in list mode, we have added 3 custom classes to the output to make it easier to format with css.The widget where you'll use this tag, no matter if it's a headline or anything else, and display the elements in list form, and even in multi-leveling mode, here's a more general css code to easily format it.

Remember to give this class, _**"widgetcustomclass"**_, to the widget you are using to display the dynamic label.

```
.widgetcustomclass ul {
    list-style-type: none;
    padding-inline-start: 0px;
}

.widgetcustomclass li.hw-sub-level {
    padding-inline-start: 15px;
}

.widgetcustomclass li {
    margin: 15px 0 15px 0;
}

.widgetcustomclass .hw-top-level {
    width: 100%;
}

.widgetcustomclass  span.hw-counter {
    float: right;
    font-size: 14px;
    border-radius: 0;
    background-color: red;
    color: white;
    padding: 5px;
}
```