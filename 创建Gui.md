### 初始化
要开始使用Gui库，需要初始化一个 `Guimanager` 实例。

```java
public class ExamplePlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        // 初始化Guimanager，不需要存起来，可以直接使用 `GuiManager.instance()` 获取
        new GuiManager(this);
    }

    @Override
    public void onDisable() {
        // 关闭
        GuiManager.instance().close();
    }
}
```

### 创建Gui
```java
public static void open(Player player) {
    // 创建一个新的Gui实例
    GuiCustom gui = new GuiCustom(player);
    // 设置Gui的行数
    gui.line(3);
    // 设置Gui的标题
    gui.title("Test Gui");
    // 将Gui的第2格设置为一个苹果
    gui.draw().set(Slot.of(1), Button.of(player-> new ItemStack(Material.APPLE)));
    // 为玩家显示该Gui
    gui.openGui();
}
```