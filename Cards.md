# Branching Upgrades on Cards
An interface that has to be implemented on the card that is supposed to have a branching upgrade. This allows the card to have two distinct upgrade paths which the player can choose between when smithing.

Implementation example:
```Java
public class CoolCard extends CustomCard implements BranchingUpgradesCard
{
    ...
  @Override
  public void upgrade() {
    if (!this.upgraded) {
      upgradeName();
      if (isBranchUpgrade()) {
        branchUpgrade();
      } else {
        baseUpgrade();
      } 
    } 
  }

  public void baseUpgrade() {
    ...
  }
  
  public void branchUpgrade() {
    ...
  }
}
```

# Common Keyword Icons
Boolean SpireField on cards that, if set to true, will render small icons representing certain common keywords in the top-right of the card. 
If the icons are present, the tooltips for the card are automatically added. This allows the card text to not include them and saving some space.

The following keywords can be replaced by an icon:

Innate, Ethereal, Retain, Purge, and Exhaust.

Implementation example:
```Java
public class NoKeywordTextCard extends CustomCard
{
    public NoKeywordTextCard () {
        ...
        CommonKeywordIconsField.useIcons.set(this, true);
    }
}
```