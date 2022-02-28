Flavor text is a great way to add a little extra color to your cards.  They are a tooltip without a header.  You can add the flavor text to cards within the CardStrings.json.  Add a FLAVOR field like so:
```
  "${ModID}:PhantomFist": {
    "NAME": "Phantom Fist",
    "DESCRIPTION": "Deal !D! damage.",
    "FLAVOR": "It's like hitting them with a fist, except the fist is the size of a watermelon and made of steel."
  },
```
Cards without a FLAVOR field will simply not use the flavor text feature.

If for some reason you need to modify or read the flavor text in your code, there are two SpireFields you can use to do so.  
 `CardStringsFlavorField.FLAVOR` for the field in a CardStrings object, and `AbstractCardFlavorFields.flavor` for the field in an AbstractCard object.

It is recommended that you change the box color and text color from their default values.  Cards can have the color of the flavor text box set with the SpireField `AbstractCardFlavorFields.boxColor`.  They can also have the color of their text set with the SpireField `AbstractCardFlavorFields.textColor`.