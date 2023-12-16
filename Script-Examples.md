Villager Roller script from tutorial:

```c#
float perc = 100.0 * villagerRoller.getPrice() / villagerRoller.getMinPrice();

string textcolor = "#FFFFFF";
if (!villagerRoller.isMaxLevel()) {
    textcolor = "#A0A0A0"; // grey
} else if (perc == 100) {
    textcolor = "#00FF1D"; // bright green
} else {
    // gradient from green (at 100%) to red (at 200% or more)
    textcolor = color.gradient("#7FFF8E", "#FF7F7F", (perc - 100) / 100);
}

main.systemMessage("#0094FF", "[Roller]",
    textcolor,
    villagerRoller.getEnchantmentName() + " " + 
    convert.toString(villagerRoller.getLevel()) + " @ " +
    convert.toString(villagerRoller.getPrice()) + " --- " +
    convert.toString(perc, 0) + "%");

boolean skip =
    // curses
    villagerRoller.getEnchantmentName() == "Curse of Vanishing" ||
    villagerRoller.getEnchantmentName() == "Curse of Binding" ||
    // protections
    villagerRoller.getEnchantmentName() == "Fire Protection" ||
    villagerRoller.getEnchantmentName() == "Blast Protection";

if (!skip && villagerRoller.isMaxLevel() && villagerRoller.isBestPrice()) {
    villagerRoller.stop();
}
```

Villager Roller part for Status Overlay script from tutorial video:

```c#
if (villagerRoller.isActive()) {
    main.setOverlayHorizontalPosition("center");
    main.setOverlayVerticalPosition("middle");
    main.addText(villagerRoller.getState());
}
```