The forge anvil has 6 different possible methods you can use.

the package is `mods.dautils.utils.ForgeAnvil`

`ForgeAnvil.addRecipe(IItemStack itemInput1, IItemStack itemInput2, IItemStack itemInput3, IItemStack itemInput4, IItemStack itemOutput)`
It creates a forge anvil hammering recipe with default of 5 hammers.

`ForgeAnvil.addRecipe(IItemStack itemInput1, IItemStack itemInput2, IItemStack itemInput3, IItemStack itemInput4, IItemStack itemOutput, int hammerAmount)`
This method creates a forge anvil hammering recipe with a hammering amount that you can define.

`ForgeAnvil.removeRecipe(IItemStack itemInput1, IItemStack itemInput2, IItemStack itemInput3, IItemStack itemInput4)`
This removes a recipe with the inputs that you can define.
Note: this method is untested. So it might not work. 

`ForgeAnvil.addSharpeningRecipe(IItemStack itemInput, IItemStack itemOutput, int sharpeningAmount)`
This method creates a forge anvil sharpening recipe.

`ForgeAnvil.addSharpeningRecipe(IItemStack itemInput, IItemStack itemOutput)`
This method creates a forge anvil sharpening recipe. With default of sharpening 5 times.

`ForgeAnvil.removeSharpeningRecipe(IItemStack itemInput)`
Removes a sharpening recipe, this is untested.