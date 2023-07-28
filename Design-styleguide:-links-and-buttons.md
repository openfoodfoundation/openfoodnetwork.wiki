# Figma component page
https://www.figma.com/file/Natl2ruQYae1uoJxJLAZJG/Back-Office-Component-Library?type=design&node-id=9%3A338&mode=design&t=1wiZVQN51RwsjvVZ-1


# Links
Default links use a combination of the teal colours spectrum. They can include icons, but to keep the link+icon balanced, text and the icon font have different font sizes.

- Regular link, 14px
- Icon, 11px

![Screenshot 2023-07-28 at 9 25 31](https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/c3751194-2488-4b30-930c-7aa2240c1b24)


| State | Colour |
|---|---|
|Default|$teal|
|Hover|$orient|
|Active|$dark-blue|


# Buttons
Buttons can come in different colors, styles, sizes and might include icons. Depending on the context of the page or the section of a page,  different styles should be applied. 
A baseline for size is:
- relaxed (height 40px)
- regular (height 32px)
- condensed (height 26px)

![Screenshot 2023-07-05 at 15 14 07](https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/89dc67a8-a035-4a19-bab7-838950443a9f)

This should give enough size options for buttons to be used by themselves (for example page empty states - relaxed), near fields (for example a search component - regular) or embedded in smaller containers (for example inside a table row - delete product).

## Primary button
The primary button uses Teal/Allports background and white labels/icons. It should be ideally only used for the main action on a page or in a flow. A basic example is for when in a page you can create a new item (New product, New order cycle, New Order, New Enterprise).
It can include an icon on the left side, but it's not necessary. The icon is coming from FontAwesome, and size follows the label.

| State | Style | Example |
|---|---|---|
|Default|White on Allports, left and right padding 12px, spacing between icon and label 8px, font and icon size 14px|![Screenshot 2023-07-03 at 14 53 29](https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/9236a993-c197-4047-ae72-61fdc4274656)|
|Hover|White on Orient, 14px|![Screenshot 2023-07-03 at 14 53 44](https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/e5a56023-a31a-4573-9f3f-52e70af2fb30)|
|Active|White on Orient,1px inner border Sherpa Blue, 14px|![Screenshot 2023-07-03 at 14 53 57](https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/cdef9227-14a9-4e0d-97cc-f775b4b877ca)|
|Focus|Default browser|TBD|
|Disabled|TBD|TBD|

## Secondary button
The secondary button uses a white background and Orient for labels and icons. It should be for prominent actions that are not the primary purpose of the page. See an example used for search in the product list page.

<img width="344" alt="Screenshot 2023-07-03 at 18 55 29" src="https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/7637fca5-1f5c-4dc7-9119-add32d6a29f7">

It can also be used as a secondary option when combined with a primary button. See an example for empty state in product list.

<img width="462" alt="Screenshot 2023-07-03 at 18 55 50" src="https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/02a32a23-15cc-4baf-b6b4-af462c04919d">

It can include an icon on the left side, but it's not necessary. The icon is coming from FontAwesome, and size follows the label.

| State | Style | Example |
|---|---|---|
|Default|Orient on White, 1px inner border Orient, left and right padding 12px, spacing between icon and label 8px, font and icon size  14px|<img width="116" alt="Screenshot 2023-07-03 at 18 48 20" src="https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/4d53edbe-61ff-4eea-8b8b-48afe60cbf35">|
|Hover|Orient on Mystic, 1px inner border Orient, 14px|<img width="111" alt="Screenshot 2023-07-03 at 18 48 27" src="https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/912c380f-58af-4387-8877-d3b05d0a378b">|
|Active|Sherpa Blue on Mystic, 1px inner border Sherpa Blue|<img width="117" alt="Screenshot 2023-07-03 at 19 01 39" src="https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/c60e6790-94c9-4d5b-a4af-7657ecfbf9d2">|
|Focus|Default browser|TBD|
|Disabled|TBD|TBD|

## Secondary button - disruptive
Disruptive buttons should only be used for deleting entities or canceling an action. Secondary disruptive buttons should be used within a page, when they are not the primary action and/or when we don't want to draw too much attention to the button itself.

| State | Style | Example |
|---|---|---|
|Default|Mojo on White, 1px inner border Mojo, left and right padding 12px, spacing between icon and label 8px, font and icon size 14px|![Screenshot 2023-07-05 at 15 22 40](https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/9189d37e-c177-4b1c-97c0-b755862f6895)|
|Hover|White on Fair Pink, 1px inner border Mojo, 14px|![Screenshot 2023-07-05 at 15 22 45](https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/58722ea6-c391-4f85-91bb-6c08d48d0aa9)|
|Active|White on Roof Terracotta, 1px inner border Roof Terracotta, 14px|![Screenshot 2023-07-05 at 15 22 49](https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/22c89d05-3f3b-4d3a-a7b6-bf9da620692e)|
|Focus|Default browser|TBD|
|Disabled|TBD|TBD|
