# Colors
| name  | technical name  | old name  | html code   |
|---  |---  |---  |---  |
| White   | `$white`   | `$color-1`  | ![#ffffff](https://placehold.it/30x30/ffffff?text=) `#ffffff` |
| Green (Key Lime Pie)  | `$green`   | `$color-2`  | ![#9fc820](https://place-hold.it/30x30/9fc820?text=) `#9fc820` |
| Teal (Allports)   | `$teal`  | `$color-3`  | ![#008397](https://place-hold.it/30x30/008397?text=) `#008397` |
| Sherpa Blue   | `$dark-blue`   | `$color-4`  | ![#004E5B](https://place-hold.it/30x30/004E5B?text=) `#004E5B` |
| Red/Orange (Mojo)   | `$red`   | `$color-5`  | ![#c85136](https://place-hold.it/30x30/c85136?text=) `#c85136` |
| Yellow (Pizazz)   | `$yellow`  | `$color-6`  | ![#ff9300](https://place-hold.it/30x30/ff9300?text=) `#ff9300` |
| Light grey (Porcelain)  | `$light-grey`  | `$color-7`  | ![#EFF1F2](https://place-hold.it/30x30/EFF1F2?text=) `#EFF1F2` |
| Near-black (Shark)  | `$near-black`  | `$color-8`  | ![#191C1D](https://place-hold.it/30x30/191C1D?text=) `#191C1D` |
| Dark grey (Outer Space)   | `$dark-grey`   | `$color-9`  | ![#2E3132](https://place-hold.it/30x30/2E3132?text=) `#2E3132` |
| Orient   | `$orient`  |   | ![#006878](https://place-hold.it/30x30/006878?text=) `#006878` |
| Mystic   | `$mystic`  |   | ![#D9E8EB](https://place-hold.it/30x30/D9E8EB?text=) `#D9E8EB` |
| Silver Sand   | `$silver-sand`  |   | ![#BABDBE](https://place-hold.it/30x30/BABDBE?text=) `#BABDBE` |
| Athens Grey   | `$athens-grey`  |   | ![#F8F9FA](https://place-hold.it/30x30/F8F9FA?text=) `#F8F9FA` |
| Fair Pink   | `$fair-pink`  |   | ![#FFEFEB](https://place-hold.it/30x30/FFEFEB?text=) `#FFEFEB` |
| Roof Terracotta   | `$roof-terracotta`  |   | ![#B83B1F](https://place-hold.it/30x30/B83B1F?text=) `#B83B1F` |
| Totem Pole   | `$totem-pole`  |   | ![#9A260C](https://place-hold.it/30x30/9A260C?text=) `#9A260C` |


Source: https://github.com/openfoodfoundation/openfoodnetwork/blob/backoffice-ui-uplift/app/webpacker/css/admin_v3/globals/palette.scss

## Color groups
These colors follow the same palette, just different tone

| | Name  | Should be primarily used for |
|---|---|---|
| ![#004E5B](https://place-hold.it/30x30/004E5B?text=) | Sherpa Blue | Visited links, table headers |
| ![#006878](https://place-hold.it/30x30/006878?text=) | Orient | Primary button hover |
| ![#008397](https://place-hold.it/30x30/008397?text=)  | Allports | Buttons, links |
| ![#D9E8EB](https://place-hold.it/30x30/D9E8EB?text=)  | Mystic | Secondary button hover |

| | Name  | Should be primarily used for |
|---|---|---|
| ![#9A260C](https://place-hold.it/30x30/9A260C?text=) | Totem Pole | Disruptive buttons |
| ![#B83B1F](https://place-hold.it/30x30/B83B1F?text=) | Roof Terracotta | Disruptive buttons |
| ![#c85136](https://place-hold.it/30x30/c85136?text=) | Mojo | Menu, Navigation, Disruptive buttons |
| ![#FFEFEB](https://place-hold.it/30x30/FFEFEB?text=)  | Fair Pink | Disruptive buttons |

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
| Dropdown list shadow | For when a dropdown is open | Shark | box-shadow: 0px 0px 8px 0px rgba(25, 28, 29, 0.25);|