The forge anvil has 4 different possible methods you can use.

the package is `mods.dautils.Smeltery`

`Smeltery.addRecipe(IItemStack itemInput1, ILiquidStack fluidOutput, int minOrbTier, int processTime)`
Adds an IItemstack input recipe.

`Smeltery.addRecipe(IOreDictEntry itemInput1, ILiquidStack fluidOutput, int minOrbTier, int processTime)`
Adds an IOreDictEntry item input recipe.
Note: This method is currently not working.

`Smeltery.removeRecipe(IItemStack itemInput1, ILiquidStack fluidOutput)`
Removes a recipe with IItemStack input and ILiquidStack fluid output.
Note: This is untested, it might not work.

`Smeltery.removeRecipe(IOreDictEntry itemInput1, ILiquidStack fluidOutput)`
Removes a recipe with IOreDictEntry input and ILiquidStack fluid output.
Note: This is untested, it might not work.
