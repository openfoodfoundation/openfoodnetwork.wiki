# Colors
| name  | technical name  | old name  | html code   |
|---  |---  |---  |---  |
| White   | `$white`   | `$color-1`  | ![#ffffff](https://placehold.it/30x30/ffffff?text=)   |
| Green (Key Lime Pie)  | `$green`   | `$color-2`  | ![#9fc820](https://place-hold.it/30x30/9fc820?text=)  |
| Teal (Allports)   | `$teal`  | `$color-3`  | ![#008397](https://place-hold.it/30x30/008397?text=)  |
| Sherpa Blue   | `$dark-blue`   | `$color-4`  | ![#004E5B](https://place-hold.it/30x30/004E5B?text=)  |
| Red/Orange (Mojo)   | `$red`   | `$color-5`  | ![#c85136](https://place-hold.it/30x30/c85136?text=)  |
| Yellow (Pizazz)   | `$yellow`  | `$color-6`  | ![#ff9300](https://place-hold.it/30x30/ff9300?text=)  |
| Light grey (Porcelain)  | `$light-grey`  | `$color-7`  | ![#EFF1F2](https://place-hold.it/30x30/EFF1F2?text=)  |
| Near-black (Shark)  | `$near-black`  | `$color-8`  | ![#191C1D](https://place-hold.it/30x30/191C1D?text=)  |
| Dark grey (Outer Space)   | `$dark-grey`   | `$color-9`  | ![#2E3132](https://place-hold.it/30x30/2E3132?text=)  |
| Orient   | `$orient`  | `$color-10`  | ![#006878](https://place-hold.it/30x30/006878?text=)  |
| Mystic   | `$mystic`  | `$color-11`  | ![#D9E8EB](https://place-hold.it/30x30/D9E8EB?text=)  |
| Silver Sand   | `$silver-sand`  | `$color-12`  | ![#BABDBE](https://place-hold.it/30x30/BABDBE?text=)  |
| Athens Grey   | `$athens-grey`  | `$color-13`  | ![#F8F9FA](https://place-hold.it/30x30/F8F9FA?text=)  |


Source: https://github.com/openfoodfoundation/openfoodnetwork/blob/backoffice-ui-uplift/app/webpacker/css/admin_v3/globals/palette.scss

## Color groups
These colors follow the same palette, just different tone

| | Name  | Should be primarily used for |
|---|---|---|
| ![#004E5B](https://place-hold.it/30x30/004E5B?text=) | Sherpa Blue | Visited links, table headers |
| ![#006878](https://place-hold.it/30x30/006878?text=) | Orient | Primary button hover |
| ![#008397](https://place-hold.it/30x30/008397?text=)  | Allports | Buttons, links |
| ![#D9E8EB](https://place-hold.it/30x30/D9E8EB?text=)  | Mystic | Secondary button hover |

|  | Name  | Should be primarily used for |
|---|---|---|
| ![#191C1D](https://place-hold.it/30x30/191C1D?text=) | Shark | Body text, Headers, any text that's not interactive |
| ![#2E3132](https://place-hold.it/30x30/2E3132?text=)  | Outer Space | Primary and secondary nav |
| ![#BABDBE](https://place-hold.it/30x30/2E3132?text=)  | Silver Sand | Placeholder text |

| ![#EFF1F2](https://place-hold.it/30x30/EFF1F2?text=)  | Porcelain | Table backgrounds, dividers (see secondary nav bottom line, dividers between condensed rows in tables |

|  ![#F8F9FA](https://placehold.it/30x30/F8F9FA?text=) | Athens Grey | Primary text fields/dropdowns (search on a page) |
|  ![#ffffff](https://placehold.it/30x30/ffffff?text=) | White | Body background, colored button labels |

# Shadow styles
| Name  | Primarily used for | Baseline color | Code snippet | 
|---|---|---|---|
| Main menu shadow | Main menu | Shark | box-shadow: 0px 1px 0px rgba(25, 28, 29, 0.05), 0px 2px 2px rgba(25, 28, 29, 0.07); |
| Table relaxed row shadow | Underline for rows (relaxed - 56px height) of a table | Shark | box-shadow: 0px 1px 0px rgba(25, 28, 29, 0.05); |

# Fonts and text styles
The primary font used should always be [Open Sans](https://fonts.google.com/specimen/Open+Sans).
We have decided to stick to using pixels and not rems because of the risk of having to refactor multiple pages in trying to transition to a different size system. So let's keep pixels.

**Default body size is 14px.** General rule is to try to work with that first, also playing with different weights, and only if for some reason that's not good, move to a different size.

| Type | Size desktop | Used for |
|---|---|---|
|Body| 14px | Body text, Secondary top menu, Main button label, Table titles, Table text, Pagination labels, Text/search/dropdown fields |
|H1| 24px | Page titles |
|Highlight text| 16px | This is an alternative for when body text is not big enough - Primary top menu, loading state for whole page, empty and error states for whole page |
|Caption| 12px | Text/search/dropdown titles, Text/search/dropdown error messages, hint texts and counters |

# Size and spacing
As much as possible, size and spacing should be a multiple of 4px. This is obviously not always applicable, but let's look at an example with the primary button.
![Screenshot 2023-07-03 at 15 07 42](https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/fdc0bd50-4d89-44ed-b61e-96fa1d64334d)
- its height is 40px, width is variable depending on the icon and label, so it's not applicable.
- in this case the button height dictates vertical spacing (label and icon are be vertically aligned to the container), so we are not able to apply the rule
- we still can decide spacing between the side borders and between icon and label, so we go with a 12px spacing from the borders, and 8px spacing between the icon and the label

As you can see from the example, there are some measures that follow the 4px rule, and some that don't. The ones that don't are dependent on constraints that don't allow us to apply the rule.

# Icons
For icons we are using FontaAwesome v3.21. This is self-hosted and available [here](https://github.com/openfoodfoundation/openfoodnetwork/tree/master/app/webpacker/fonts).

# Buttons
## Primary button
The primary button uses Teal/Allports background and white labels/icons. It should be ideally only used for the main action on a page or in a flow. A basic example is for when in a page you can create a new item (New product, New order cycle, New Order, New Enterprise).
It can include an icon on the left side, but it's not necessary. The icon is coming from FontAwesome, and size follows the label.

| State | Style | Example |
|---|---|---|
|Default|White on Allports,left and right padding 12px, spacing between icon and label 8px, font and icon size 14px|![Screenshot 2023-07-03 at 14 53 29](https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/9236a993-c197-4047-ae72-61fdc4274656)|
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



# Table styles
## Container
Container uses Porcelain as background, and always has 4px margins for left, right and bottom. Top depends on title row (see below)
## Title row
Title labels use Sherpa Blue. Hover states TBD.
Titles should always follow the alignment of the data that's displayed. Depending on the data, it could be left or right, almost never center aligned.
## Rows
Rows can have different height, depending on use cases. They can be [condensed, regular or relaxed](https://pencilandpaper.io/articles/ux-pattern-analysis-enterprise-data-tables/#row-management). Depending on the type, they have different styles.
| Type  | Height | Primarily used for | Shadow | Spacing between rows | 
|---|---|---|---|---|
Condensed | 40px | no shadow | Variants in product list | 2px |
Regular | 48px | TBD | TBD | TBD |
Relaxed | 56px | has shadow (see shadow section) | Products in product list | 4px |
## Combined rows
In more complex tables, different types of rows can be combined and connected. The product list table is designed with relaxed rows, and each relaxed row includes condensed rows.

![Screenshot 2023-06-14 at 11 10 31](https://github.com/openfoodfoundation/openfoodnetwork/assets/6696729/357e6ee7-d286-4613-bac5-c984d5e11a76)

# Navigation and menus
As a general rule, navigation and menus use Mojo as the main color.
