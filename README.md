# MineSpace · 矿山安全空间态势组件

原生 JS + SVG，2.5D 等轴测立体线框，零依赖、无需构建，可直接嵌入任意 HTML。

## 文件
| 文件 | 说明 |
| --- | --- |
| `mine-space/iso.js` | 等轴测投影 + 立体线框引擎（背面消隐虚线、面着色、深度排序） |
| `mine-space/shapes.js` | 40+ 种参数化组件（含地表层与井下水平采掘/硐室组件）+ 7 种折线工具（含 3D 拱形井下巷道/顺槽） |
| `mine-space/mine-space.js` | 编辑器 / 预览 / 四色态势 / 报警联动 / API |
| `mine-space/mine-space.css` | 样式（暗黑大屏 / 工程蓝图两套主题） |
| `mine-space/demo-layout.js` | 示例煤矿工业广场布局 + 示例报警（可选） |
| `index.html` | 完整编辑器（`index.html#preview` 直接进入预览） |
| `embed-demo.html` | 只读嵌入 + 业务系统推送报警示例 |

## 嵌入
```html
<link rel="stylesheet" href="mine-space/mine-space.css">
<div id="space" style="height:700px"></div>
<script src="mine-space/iso.js"></script>
<script src="mine-space/shapes.js"></script>
<script src="mine-space/mine-space.js"></script>
<script>
  var ms = MineSpace.create('#space', {
    mode: 'preview',          // 'edit' | 'preview'
    readonly: true,           // 只读：隐藏编辑入口
    layout: layoutJson,       // 编辑器“导出”得到的 JSON
    alarms: [],               // 初始报警
    autoClear: true,          // 点“消警”时组件内部移除该报警
    onChange: function (layout) {},       // 编辑后布局变化（保存入库）
    onSelectZone: function (info) {},     // 预览中点击区域
    onAlarmClick: function (alarm) {},
    onAlarmClear: function (alarm) {},    // 点“消警”
    onModeChange: function (mode) {}
  });
</script>
```

## 报警数据
```js
ms.addAlarm({ id: 'A1', zoneId: 'ZONE-GAS', level: 1, type: '瓦斯浓度超限', message: 'CH4 1.35%', time: Date.now() });
// level: 1 红/重大 | 2 橙/较大 | 3 黄/一般 | 4 蓝/低；也接受 'critical' | 'high' | 'medium' | 'low' | 'red'…
ms.setAlarms(list); ms.removeAlarm(id); ms.clearAlarms();
```
报警通过 `zoneId` 路由到区域：所有 zoneId 相同的组件（建筑、围栏、皮带、多边形区域）一起变色。
区域颜色 = 取「实时报警最高等级」与「固有风险等级」中更严重的一个（画布设置里可关闭“平时显示固有风险色”）。

## 其他 API
`getLayout()` `setLayout(json)` `setMode(m)` `setLevel(levelId)` `getLevel()` `getLevels()` `focusZone(zoneId)` `getZoneStatus(levelId?)` `fit()` `setTheme('sketch'|'dark'|'blueprint')` `undo()` `redo()` `destroy()`

