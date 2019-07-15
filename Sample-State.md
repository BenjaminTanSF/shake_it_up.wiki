```javascript
{
  entities: {
    drink: {
      11013: {
        id: "11013",
        strName: "Alaska Cocktail",
        strCategory: "Ordinary Drink",
        strAlcoholic: "Alcoholic",
        strGlass: "Cocktail glass",
        strInstructions: "Stir all ingredients with ice, strain contents into a cocktail glass. ...",
        strDrinkThumb: "https://www.thecocktaildb.com/images/media/drink/wsyryt1483387720.jpg",
        strIngredient1: "Orange bitters",
        strIngredient2: "Gin", 
        strIngredient3: "Yellow Chartreuse", 
        strIngredient4: "Lemon peel",
        strMeasure1: "2 dashes",
        strMeasure2: "1 1/2 oz" 
      },
      11010: {
        id: "11010",
        strName: "After Dinner Cocktail" ,
        strCategory: "Ordinary Drink",
        strGlass: "Cocktail glass",
        strInstructions: "Shake all ingredients (except lime wedge) with ice and strain into a c...",
        strDrinkThumb:
        "https://www.thecocktaildb.com/images/media/drink/vtytxq1483387578.jpg",
        strIngredient1:"Apricot brandy",
        strIngredient2:"Triple sec",
        strIngredient3: "Lime",
        strMeasure1: "1 oz",
        strMeasure2: "1 oz",
        strMeasure3: "1"
      }
    },
    ingredients: {
      1: {
        id: 1,
        name: "apricot brandy",
        drinks: [11010, 11011, 15849, 11050, 11034, 11339]
      },
      2: {
        id: 2,
        name: "yellow chartreuse",
        drinks: [11013]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    newSearch: ["Please fill in the required fields"]
  }
}