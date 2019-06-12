Cirro allows you to optionally set an icon to display at the side of a category or sub-category name. These are purely visual and make no difference to how your forum looks, but is useful as a visual aid, such as a hammer icon for a `Moderation` category or a die icon for a `Board Games` sub-category.  

Icons are provided by [Font Awesome](https://fontawesome.com/icons), and this guide will show you how to add the icons.

## Find an icon
You'll need an icon off the Font Awesome gallery to use. Head to [fontawesome.com/icons](https://fontawesome.com/icons) and search for the icon you want, then click on it.  

At the top, you should see a line of HTML. In this case, I chose the `ad` icon, so the HTML line is `<i class="fas fa-ad"></i>`. Click on it to copy it, and now you're ready.

## Adding the icon
Head back to your admin panel and copy the new HTML line into the `Icon` field of the category/sub-category creation (or edit) box. You can then confirm it, and there you go - you should now have an icon appear next to the name of the category or sub-category!

## Notes
- The icon function really just takes whatever HTML you put in and inserts it next to the category/sub-categories name. That means that technically, you can add anything there, including plain text, a Bulma tag or component, or another icon from another service.
- As they are HTML, `<script>` tags are filtered out. No, as hard as you try, you won't be `alert`ing people.