# Creating Categories

Categories are the way to split configurations into different organized parts of a panel so players have a better time searching for what they want to modify.

Categories directly depend on the page and must be attached to one.

_The values you can set for the categories are constantly being updated so I recommend checking from time to time the parameters or wiki._

### Creation Method

If you don't care about the categories that much you can use the easy access method to create categories.

```csharp
CCategory category = ConfigAPI.CreateCategoryAuto("Name",myPage, Color.white);
```

However if this method does not fit your needs, you can use the category builder.

```csharp
CPage page = new CCategoryBuilder() {
    Page = myPage,
    ID = "my-mod-name_category_my-custom-category",
    Color = Color.blue,
    Name = "My category",
}
```

### Parameters

These are the values you can modify from pages:

-   `ID`: The **unique** identifier for the category
-   `Page`: The CPage (or ID of the page) parent of this category
-   `Name`: The name that will be shown in the in-game menu
-   `Color`: The background color of the category (defaults to white)
