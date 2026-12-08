# 轮盘控制器、界面与毛玻璃渲染 (`WheelScreenController` / `WheelScreen` / `WheelWidget`)

<BranchContextCard branch="26.4" />

构建好 `WheelMenuModel` 后，如何将它绑定到客户端按键上，实现按住（`HOLD`）或点按（`TAP`）呼出轮盘？如果在完全自定义的 `Screen` 中不想用默认的 `WheelScreen`，能否单独把轮盘当作一个 `AbstractWidget` 嵌入自己的界面？本篇详解 `WheelScreenController`、`WheelScreen`、`WheelWidget` 以及毛玻璃背景 `WheelFrostedBackground`。

---

## 一、 使用 `WheelScreenController` 绑定快捷键呼出轮盘

`WheelScreenController` 封装了 `TAP` 和 `HOLD` 两种模式的屏幕生命周期管理，自动处理玩家在按住期间因受伤、打开聊天栏或按 `ESC` 提前关闭了 `WheelScreen` 等边界状况。

### 完整代码示例：绑定按键事件驱动 `HOLD` 与 `TAP` 轮盘

```java
package com.example.mymod.client.input;

import com.example.mymod.MyMod;
import com.example.mymod.client.wheel.ToolModeWheelMenus;
import com.mojang.blaze3d.platform.InputConstants;
import dev.anvilcraft.lib.v2.wheel.api.WheelMenuModel;
import dev.anvilcraft.lib.v2.wheel.client.input.WheelScreenController;
import net.minecraft.client.KeyMapping;
import net.minecraft.client.Minecraft;
import net.minecraft.resources.Identifier;
import net.neoforged.api.distmarker.Dist;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;
import net.neoforged.neoforge.client.event.ClientTickEvent;

@EventBusSubscriber(modid = MyMod.MOD_ID, value = Dist.CLIENT)
public final class WheelKeyHandler {
    private static final WheelScreenController CONTROLLER = new WheelScreenController();
    private static WheelMenuModel cachedModel;

    // 示例按键与分类（实际项目中请通过 RegisterKeyMappingsEvent 注册）
    public static final KeyMapping.Category CATEGORY = new KeyMapping.Category(
        Identifier.fromNamespaceAndPath(MyMod.MOD_ID, "wheel")
    );
    public static final KeyMapping HOLD_WHEEL_KEY = new KeyMapping(
        "key.my_mod.hold_wheel",
        InputConstants.Type.KEYBOARD,
        InputConstants.KEY_R,
        CATEGORY
    );

    private static boolean wasHolding = false;

    private WheelKeyHandler() {
    }

    private static WheelMenuModel getModel() {
        if (cachedModel == null) {
            cachedModel = ToolModeWheelMenus.createMultiToolMenu();
        }
        return cachedModel;
    }

    @SubscribeEvent
    public static void onClientTick(ClientTickEvent.Post event) {
        Minecraft mc = Minecraft.getInstance();
        if (mc.player == null) return;

        // 方式 A：驱动按住呼出、松开触发 (HOLD 模式)
        boolean isKeyDown = InputConstants.isKeyDown(HOLD_WHEEL_KEY.getKey().getValue());

        if (isKeyDown && !wasHolding && mc.gui.screen() == null) {
            wasHolding = true;
            CONTROLLER.onHoldKeyPressed(getModel());
        } else if (!isKeyDown && wasHolding) {
            wasHolding = false;
            CONTROLLER.onHoldKeyReleased();
        }
    }

    /**
     * 方式 B：在物品右键或点按快捷键时直接以 TAP 模式打开轮盘（支持点击进入二级子菜单）
     */
    public static void openToolWheelTap() {
        CONTROLLER.openTap(getModel());
    }
}
```

---

## 二、 公开类 API 详解

### 1. `WheelScreenController`（`dev.anvilcraft.lib.v2.wheel.client.input.WheelScreenController`）

| 方法签名 | 返回值 | 说明 |
| :--- | :--- | :--- |
| `public void openTap(WheelMenuModel menuModel)` | `void` | 以 `WheelOpenMode.TAP` 点按模式打开 `WheelScreen`。 |
| `public void onHoldKeyPressed(WheelMenuModel menuModel)` | `void` | 当检测到热键按下时调用：若当前尚未打开 `currentHoldScreen`，则创建 `WheelScreen.hold(menuModel)` 并设为当前屏幕。 |
| `public void onHoldKeyReleased()` | `void` | 当检测到热键松开时调用：若当前屏幕仍是刚才打开的 `currentHoldScreen`，则调用 `screen.triggerFromHoldRelease()` 触发当前指向的槽位动作并执行收起动画关闭界面。 |

### 2. `WheelScreen`（`dev.anvilcraft.lib.v2.wheel.client.gui.screen.WheelScreen`）

继承自 `net.minecraft.client.gui.screens.Screen`（`isPauseScreen()` 返回 `false`，打开轮盘时不会暂停单人游戏）。

| 构造器 / 方法签名 | 返回值 | 说明 |
| :--- | :--- | :--- |
| `public WheelScreen(WheelMenuModel model, WheelOpenMode openMode)`<br>`public static WheelScreen tap(WheelMenuModel model)`<br>`public static WheelScreen hold(WheelMenuModel model)` | `WheelScreen` | 创建轮盘屏幕。按当前窗口尺寸自适应计算盘面半径、图标与文字大小（内径默认取 `min(width, height) * 0.17f`，外径默认取 `min(width, height) * 0.33f`）。 |
| `public void triggerFromHoldRelease()` | `void` | 在 `HOLD` 模式下由控制器在按键松开时调用，触发当前选中槽位的 `WheelEntryAction` 并启动关闭动画。 |
| `public boolean isChoosingDirection()`<br>`public void holdSelectionAt(double mouseX, double mouseY)`<br>`public void projectFocus(Matrix4fc projection)`<br>`public static void hideFocusCrosshair(RenderGuiLayerEvent.Pre event)` | `boolean` / `void` | 三维聚焦选向支持：当 `WheelMenuModel` 配置了 `focusTarget` / `focusSelection` 时，按住 `Ctrl` 会淡出盘面、隐藏原版准星并将白点投影到目标方块中心；移动指针可沿世界方向跨页选向，滚轮可在同向变体间切换（由 `WheelFocusProjectionMixin` 驱动投影），松开聚焦后保留当前选中项。 |
| **内置交互事件与提示**：<br>• `mouseClicked`（`TAP` 模式下左键点击触发动作或推入子菜单栈 `menuStack`）<br>• `mouseScrolled`（多页时支持连续滚动翻页与中途反向，向下滚动时右侧页移入中心；单页且无聚焦方向调整时可用滚轮按槽位顺序步进选中）<br>• `keyPressed`（按 `ESC` 时若在子菜单则退回上一级，若在根菜单则触发 `wheelWidget.onClosing()` 播放收起动画后关闭） | `boolean` | 完整处理分层翻页、多级子菜单压栈/出栈、打开/关闭过渡动画，以及基于当前可用操作显示中英文彩色文字提示（`WheelHints`，对应 `screen.anvillib_wheel.hint.*`）。 |

### 3. `WheelWidget`（可独立复用的轮盘 GUI 控件）

位于 `dev.anvilcraft.lib.v2.wheel.client.gui.component.WheelWidget`，继承自原版 `AbstractWidget`。

**视觉与动画特性**：
- **展开与收起动画**：默认支持 `delay = 150ms` 延迟防闪烁、`animationMs = 300ms` 展开动画与 `closingAnimationMs = 150ms` 收起动画；
- **分层多页轮播（`WheelPageLayer`）**：当菜单存在多页时，在中心轮盘左右两侧对称绘制逐层缩小并渐隐的相邻页；每页通过独立离屏渲染目标（`WheelPageLayer`，提供 `renderTarget()`、`clear(RenderTarget)`、`endFrame()`、`close()`）与 `page_mask` 着色器管线（`LibRenders.PAGE_BEGIN` / `PAGE_MASK`，并对外提供 `PAGE_BEGIN_GUI`、`PAGE_MASK_GUI`、`RING_GUI`、`SELECTION_GUI`、`ANNULAR_SECTOR_GUI`、`FROSTED_DISC_GUI` 等 `GuiPipeline` 包装器供 `GuiElementRenderState#pipeline()` 使用）合成透明图层，支持连续滚动翻页与中途反向；
- **鼠标停驻外扩动效（Settle Expand）**：当鼠标在某个扇区停留超过 `SETTLE_DELAY_MS = 500ms` 后，高亮环扇的内外缘会在 `200ms` 内平滑向外扩张 `2px`；
- **多层合成渲染**：依次绘制 `WheelFrostedBackground` 高斯模糊毛玻璃圆盘 → `SdfGraphics` 半透明深色底盘 → 中心白色分隔圆环 → 指向鼠标方向的尖括号指示器（Hover Chevron）→ 扇区高亮（`AnnularSectorRenderState` 或 `DOT` 发光点）→ 扇区自定义渲染器与标题 → 中心放大 1.4 倍的当前选中项标题与底部分页指示器。

| 关键构造器 / 方法签名 | 说明 |
| :--- | :--- |
| `public record RawSection(Component title, @Nullable SectionRenderer renderer, boolean selectable)` | 传给 `WheelWidget` 的原始扇区定义（其中 `SectionRenderer` 为 `void render(GuiGraphicsExtractor, Matrix3x2fStack, int w, int h)`）。 |
| `public WheelWidget(int x, int y, int width, int height, float ringInnerRadius, float ringOuterRadius, List<RawSection> sections, int deadZone)`（共 8 个构造器重载，可精细定制所有动画时长、颜色、偏移角度 `degreeOffsetAngle` 与文本缩放） | 构造轮盘控件，自动按 `sections.size()` 均分 $360^\circ$ 计算每个扇区的起止判定角。 |
| `setSelectionEffect(WheelSelectionEffect)` / `setSelectionEffectColor(int)` / `setFrostedBackground(@Nullable WheelFrostedBackground)` / `setPageState(boolean hasPrev, boolean hasNext)` | 配置选中特效样式、颜色、毛玻璃背景捕获器及上下页翻页箭头显示状态。 |
| `setPageLayers(int pageCount, int initialPage, IntFunction<List<RawSection>> sectionsForPage)`<br>`turnPage(int direction)` / `turnPage(int direction, double mouseX, double mouseY)` | 配置分层多页轮盘数据并触发带平滑过渡动画的翻页（`direction > 0` 切向下一页）。 |
| `selectFocusEntry(int pageIndex, int slot)` / `setPointerOffset(float x, float y)` / `setPointerSelectionEnabled(boolean enabled)` | 在三维聚焦选向或外部控制模式下跳转到指定页与槽位、更新指针投影偏移或禁用普通鼠标悬停覆盖选中。 |
| `getCurrentSectionIndex()` / `setCurrentIndex(int)` / `clearSelection()` / `visibleRadius()` | 获取或设置当前选中的扇区索引（指针移入空槽位或位于中心死区内时为 `-1`），以及查询当前动画插值后的可见外半径。 |
| `public void onClosing()` | 启动收起关闭动画，动画播放完毕后自动关闭当前所属 `Screen`。 |
