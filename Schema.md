## drinksByIngredients
| Name                | Type    | Details               |
|---------------------|---------|-----------------------|
| `id`                | integer | primary key, not null |
| `drinks`            | array   |                       |
| `name`              | string  | not null              |

* `drinksbylowercaseingredients` in MongoDB. 
* Table will be used to surface drinks containing user-inputted ingredients, i.e. Build a Cocktail feature.

## drinkDetails
| Name                              | Type    | Details               |
|-----------------------------------|---------|-----------------------|
| `idDrink`                         | integer | primary key, not null |
| `strName`                         | string  | not null              |
| `strCategory`                     | string  | not null              |
| `strAlcoholic`                    | string  | not null              |
| `strGlass`                        | string  | not null              |
| `strDrinkThumb`                   | string  | not null              |
| `stringredient1`                  | string  | not null              |
| `strIngredient2`                  | string  |                       |
| `strIngredient3`                  | string  |                       |
| `strIngredient4`                  | string  |                       |
| `strIngredient5`                  | string  |                       |
| `strIngredient6`                  | string  |                       |
| `strIngredient7`                  | string  |                       |
| `strIngredient8`                  | string  |                       |
| `strIngredient9`                  | string  |                       |
| `strIngredient10`                 | string  |                       |
| `strIngredient11`                 | string  |                       |
| `strIngredient12`                 | string  |                       |
| `strIngredient13`                 | string  |                       |
| `strIngredient14`                 | string  |                       |
| `strIngredient15`                 | string  |                       |
| `strMeasure1`                     | string  | not null              |
| `strMeasure2`                     | string  |                       |
| `strMeasure3`                     | string  |                       |
| `strMeasure4`                     | string  |                       |
| `strMeasure5`                     | string  |                       |
| `strMeasure6`                     | string  |                       |
| `strMeasure7`                     | string  |                       |
| `strMeasure8`                     | string  |                       |
| `strMeasure9`                     | string  |                       |
| `strMeasure10`                    | string  |                       |
| `strMeasure11`                    | string  |                       |
| `strMeasure12`                    | string  |                       |
| `strMeasure13`                    | string  |                       |
| `strMeasure14`                    | string  |                       |
| `strMeasure15`                    | string  |                       |

* drinkDetails will be used for user-inputted search, such as  cocktail name, ingredient, base liquor.
