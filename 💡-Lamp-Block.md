
[💡 Lamp Block](https://mo-mi.gitbook.io/xiaomomi-plugins/craftengine/plugin-wiki/craftengine/add-new-contents/blocks/block-behaviors/lamp-block) allows the block to turn into lit state on redstone powered. 

![image](https://github.com/user-attachments/assets/3cb76be5-7354-40fb-a2ce-479581e70438)


```yaml
blocks:
  default:copper_coil:
    behaviors:
      - type: lamp_block

```

> **提示**：Please note that all lamp blocks must have a property named litof type boolean. If you are unsure how to set up properties, please refer to [🔣 Block States]().