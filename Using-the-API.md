DynaGear adds an API for registering new materials and equipment types. Each is accessible from its own entrypoint.

## Equipment Types
All equipment types need to extend the [`EquipmentType`](https://github.com/CottonMC/DynaGear/blob/master/src/main/java/io/github/cottonmc/dynagear/api/EquipmentType.java) interface. This interface helps define various properties of an equipment type for easier generation. Equipment types are registered when the `dynagear:equipment_types` entrypoint is run, using [`EquipmentTypeAdder#addEquipmentTypes`](https://github.com/CottonMC/DynaGear/blob/master/src/main/java/io/github/cottonmc/dynagear/api/EquipmentTypeAdder.java#L13). Attempting to register equipment types at any other time will not work.

As items are dynamically generated, you will want to have your Item subclass override `getTranslationKey()` and `getText()`. See [`DynaSwordItem`](https://github.com/CottonMC/DynaGear/blob/master/src/main/java/io/github/cottonmc/dynagear/item/DynaSwordItem.java) and other DynaGear equipment subclasses for an example on how to do this.

## Materials
Materials are defined by the [`ConfiguredMaterial`](https://github.com/CottonMC/DynaGear/blob/master/src/main/java/io/github/cottonmc/dynagear/api/ConfiguredMaterial.java) class, and contain all the information for constructing both tools and armor from the material. Materials are registered when the `dynagear:materials` entrypoint is run, using [`MaterialAdder#addMaterials`](https://github.com/CottonMC/DynaGear/blob/master/src/main/java/io/github/cottonmc/dynagear/api/MaterialAdder.java). Attempting to register materials at any other time will not work.

Materials can also be defined through config, through the spec on the [main page](https://github.com/CottonMC/DynaGear/wiki). Config-defined materials will have higher priority than materials registered through code.