To see a color theme execute the following code:

    theme := MDColorTheme new.

    allVariants := theme primaryColorDarkVariants.
    theme primaryColorLightVariants do: [:each | allVariants add: each].
    allVariants add: theme primaryColor.
    theme secondaryColorDarkVariants do: [:each | allVariants add: each].
    allVariants add: theme secondaryColor.
    theme secondaryColorLightVariants do: [:each | allVariants add: each].

    Color showColors: allVariants.