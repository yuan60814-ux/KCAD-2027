# KCAD 2027 operation manual

Read menus left to right and items top to bottom. Each tutorial specifies selection, input and confirmation.

## 1. File

<!-- menu: 文件/新建 -->
### 1.1 New

1. Ctrl+N creates an independent empty drawing tab; Ctrl+Tab selects the next tab.

<!-- menu: 文件/打开 KCAD / DXF -->
### 1.2 Open KCAD / DXF

1. Press Ctrl+O, open one or more .kcad/.dxf files and verify units and dimensions.
2. Convert DWG to DXF in another application before opening.

<!-- menu: 文件/保存 -->
### 1.3 Save

1. Press Ctrl+S, choose a folder, name and format; KCAD retains working data, DXF exchanges geometry.

<!-- menu: 文件/另存为 KCAD / DXF -->
### 1.4 Save as KCAD / DXF

1. Press Ctrl+Shift+S, choose a folder, name and format; KCAD retains working data, DXF exchanges geometry.

<!-- menu: 文件/关闭当前图纸 -->
### 1.5 Close current drawing

1. Ctrl+W closes the tab. An asterisk means unsaved edits; save them if needed. Discard loses them.

<!-- menu: 文件/导出 DXF 2000… -->
### 1.5a Export DXF 2000…

Export a DXF 2000 copy without changing the open drawing. Generated machining paths stay in the KCAD project. DXF 2000 is the default for new drawings without paths.

<!-- menu: 文件/导出 PDF -->
### 1.6 Export PDF

1. Set extent and scale under Settings → Print area, then choose this item and a PDF destination.

<!-- menu: 文件/打印预览 / 打印 -->
### 1.7 Print preview / Print

1. Ctrl+P opens preview. Check paper, orientation, scale and clipping, then print.

## 2. Edit

<!-- menu: 编辑/撤销 -->
### 2.1 Undo

1. Ctrl+Z undoes the last committed edit; leave an active point prompt with Esc first.
2. Inspect the result; use Ctrl+Z to undo before retrying.

<!-- menu: 编辑/重做 -->
### 2.2 Redo

1. Ctrl+Y redoes an undone edit; new edits can clear redo history.
2. Inspect the result; use Ctrl+Z to undo before retrying.

<!-- menu: 编辑/全选可编辑对象 -->
### 2.3 Select all editable objects

1. Ctrl+A selects editable objects in the current drawing, excluding hidden/locked layers.
2. Inspect the result; use Ctrl+Z to undo before retrying.

<!-- menu: 编辑/删除 -->
### 2.4 Delete

1. Select objects and press Delete.
2. Inspect the result; use Ctrl+Z to undo before retrying.

<!-- menu: 编辑/复制到剪贴板 -->
### 2.5 Copy to clipboard

1. Select objects, Ctrl+C, switch drawing, Ctrl+V and specify placement.
2. Inspect the result; use Ctrl+Z to undo before retrying.

Press Ctrl+Shift+C or enter `COPYBASE` to set a base point. Use Ctrl+V to place that point in the destination drawing, or enter `PASTEORIG` to retain the original coordinates.

<!-- menu: 编辑/剪切到剪贴板 -->
### 2.6 Cut to clipboard

1. Ctrl+X cuts selected objects out of the source; verify the destination and use Ctrl+V.
2. Inspect the result; use Ctrl+Z to undo before retrying.

<!-- menu: 编辑/粘贴 -->
### 2.7 Paste

1. Ctrl+V previews placement; click the insertion point or press Esc to cancel.
2. Inspect the result; use Ctrl+Z to undo before retrying.

## 3. View

<!-- menu: 视图/对象 / 操作 -->
### 3.1 Objects / operations

1. Toggle the matching panel or toolbar; checked means visible.
2. Drag to change docking. Hiding does not delete geometry; enable again to restore.

<!-- menu: 视图/文本窗口 F2 -->
### 3.2 Text window F2

1. Press F2 to inspect commands, points and messages for this drawing. Press F2 again to return to the drawing.
2. Right-click to copy a selection or the command history. Each open drawing keeps its own session history.

<!-- menu: 视图/命令 -->
### 3.3 Command

1. The bottom dock shows two history lines and one active prompt. Ctrl+9 toggles the dock.
2. Type L, then 0,0 and @80<30. Press Enter after each entry and again to end the line. Use ↑ and ↓ to recall input. Esc cancels.
3. Drag the top edge to resize. Drag the left grip to move or double-click it to dock or float. Right-click to restore three lines or choose from six recent commands.

At the idle prompt, press Enter to repeat the last repeatable command. Ctrl+1 toggles the properties panel. Right-click settings let you configure menus separately when idle, when editing a selection and during a command. The command menu shows available keywords. You can also configure the right button to act as Enter.

<!-- menu: 视图/标准 -->
### 3.4 Standard

1. Toggle the matching panel or toolbar; checked means visible.
2. Drag to change docking. Hiding does not delete geometry; enable again to restore.

<!-- menu: 视图/绘图 -->
### 3.5 Draw

1. Toggle the matching panel or toolbar; checked means visible.
2. Drag to change docking. Hiding does not delete geometry; enable again to restore.

<!-- menu: 视图/修改 -->
### 3.6 Modify

1. Toggle the matching panel or toolbar; checked means visible.
2. Drag to change docking. Hiding does not delete geometry; enable again to restore.

<!-- menu: 视图/标注与工具 -->
### 3.7 Dimensions and tools

1. Toggle the matching panel or toolbar; checked means visible.
2. Drag to change docking. Hiding does not delete geometry; enable again to restore.

<!-- menu: 视图/图层与对象特性 -->
### 3.8 Layers and object properties

1. Toggle the matching panel or toolbar; checked means visible.
2. Drag to change docking. Hiding does not delete geometry; enable again to restore.

<!-- menu: 视图/放大 -->
### 3.9 Zoom in

1. Change the view scale or use the wheel near the target; entity dimensions stay unchanged.

Use the wheel to zoom around the pointer. Hold the middle button to pan or double-click it to fit. Enter `Z` and accept the default with Enter to zoom by dragging vertically. At the zoom prompt, use `W` for a window, `E` for extents, `P` to return to the previous view, `C` for a center and height, or `2X` to double the current scale. Enter `'PAN` or `'ZOOM` during drawing to adjust the view and resume point entry.

<!-- menu: 视图/缩小 -->
### 3.10 Zoom out

1. Change the view scale or use the wheel near the target; entity dimensions stay unchanged.

## 4. Format

<!-- menu: 格式/图层管理 -->
### 4.1 Layer manager

1. Create/select a layer and set name, colour, line type/width, visibility, locking and printing.
2. Check values and confirm; Cancel does not apply the settings.

<!-- menu: 格式/选中对象移到当前图层 -->
### 4.2 Move selection to current layer

1. Select editable objects. If the command comes first, select objects and press Enter.
2. Choose the destination current layer at the top, run this item and verify the object layer.
3. Inspect the result; use Ctrl+Z to undo before retrying.

## 5. Tools

<!-- menu: 工具/矩形阵列 -->
### 5.1 Rectangular array

1. Select editable objects. If the command comes first, select objects and press Enter.
2. Enter rows, columns, X spacing, Y spacing and confirm.
3. Inspect the result; use Ctrl+Z to undo before retrying.

Enter `AR`, select objects and press Enter. Use `R` and specify row and column counts, then their spacing. For a polar array, enter `P` and specify center, total count, fill angle and whether to rotate items.

<!-- menu: 工具/圆周阵列 -->
### 5.2 Polar array

1. Select editable objects. If the command comes first, select objects and press Enter.
2. Enter count including original, centre X/Y, total angle, rotate copies and confirm.
3. Inspect the result; use Ctrl+Z to undo before retrying.

<!-- menu: 工具/按数量等分 -->
### 5.3 Divide by count

1. Select editable objects. If the command comes first, select objects and press Enter.
2. Enter integer division count and confirm.
3. Inspect the result; use Ctrl+Z to undo before retrying.

<!-- menu: 工具/按距离等分 -->
### 5.4 Divide by distance

1. Select editable objects. If the command comes first, select objects and press Enter.
2. Enter positive spacing and confirm.
3. Inspect the result; use Ctrl+Z to undo before retrying.

<!-- menu: 工具/点到点测量 -->
### 5.5 Point-to-point measurement — DI

1. Pick two points and read distance/coordinate differences in the command area; geometry is unchanged.

Enter `ID` for point coordinates, `PO` to place a point, or `LI` for selected object details. With `AA`, pick at least three polygon vertices and press Enter for area and perimeter. `DIV` divides by count. `ME` places points at fixed intervals.

<!-- menu: 工具/选中对象测量 -->
### 5.6 Measure selection

1. Select editable objects. If the command comes first, select objects and press Enter.
2. Read available length/area statistics; check units and selection extent.

<!-- menu: 工具/显示全部 -->
### 5.7 Show all

1. Press Home or double-click the middle button to fit the drawing without resizing entities.

<!-- menu: 工具/运行命令脚本 SCR -->
### 5.8 Run command script SCR

1. Prepare a UTF-8 .scr with one command/value per line in interaction order, then select it to run.
2. Limit: 1 MB. Test on an empty drawing before using a work drawing.

## 6. Draw

<!-- menu: 绘图/文字输入 -->
### 6.1 Insert text

1. Enter TEXT, set text, height and rotation, confirm and pick the insertion point or enter X,Y.
2. Type or paste Chinese, English, Russian and Japanese in the same field. The on-screen keyboard inserts Russian letters or Japanese kana at the cursor. For kanji, use the system input method or paste the text.
3. Press Esc to cancel placement. Select existing text and edit its content, height or angle in the object properties.

<!-- menu: 绘图/直线 -->
### 6.2 Line — L

1. Specify a start point and subsequent points. Use `U` to undo one segment, `C` to close after at least two segments, or Enter to finish.
2. At the start point prompt, press Enter to continue from the last visible line or arc. After an arc, specify a tangent length.

<!-- menu: 绘图/多段线 -->
### 6.3 Polyline — PL

1. Enter `PL` and specify the start and following vertices. In line mode, `L` specifies length along the previous direction. `A` switches to arcs.
2. In arc mode specify the endpoint, or use `A` for an angle, `CE` for a center, `D` for a direction, `R` for a radius or `S` for a second point. `L` returns to lines.
3. Use `U` to undo, `C` to close in line mode, `CL` to close in arc mode, or Enter to finish.

<!-- menu: 绘图/线弧连续轮廓 -->
### 6.4 Line/arc contour

1. Specify in order: start → endpoints; L/A switches line/arc, arc needs middle/end points, C closes.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 绘图/圆/圆心 + 半径/圆上一点 -->
### 6.5 Circle / Center and radius/point — C

1. Pick the center, then specify the radius or a point on the circle. Use `D` to enter a diameter. Press Enter to accept a displayed default.
2. At the center prompt, use `2P` for diameter endpoints, `3P` for three points on the circle, or `TTR` for two tangencies followed by a radius.

<!-- menu: 绘图/圆/两点直径 -->
### 6.6 Circle / Two-point diameter

1. Specify in order: first diameter endpoint → opposite endpoint.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 绘图/圆/三点圆 -->
### 6.7 Circle / Three-point circle

1. Specify in order: three distinct non-collinear points.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 绘图/圆弧/三点圆弧 -->
### 6.8 Arc / Three-point arc — A

1. Enter `A`, then specify start, intermediate point and endpoint.
2. Use `C` before or after the start point to specify a center. With the center and start set, specify an endpoint, `A` for an included angle or `L` for chord length.
3. Use `E` after the start to specify an endpoint, then `A` for angle, `D` for start tangent direction or `R` for radius.

<!-- menu: 绘图/圆弧/圆心—起点—终点 -->
### 6.9 Arc / Center–start–end

1. Specify in order: choose clockwise/counterclockwise → centre → start → end.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 绘图/圆弧/起点—终点—半径 -->
### 6.10 Arc / Start–end–radius

1. Specify in order: set radius/direction first → start → end; radius must connect them.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 绘图/两角点矩形 -->
### 6.11 Rectangle by two corners — REC

1. Enter `REC` and specify opposite corners. Enter `@80,40` as the second point for a rectangle 80 wide and 40 high.
2. Before the first corner, use `F` for the fillet radius or `C` for chamfer distances. Set the corresponding values to zero for square corners.

<!-- menu: 绘图/中心 + 尺寸矩形 -->
### 6.12 Rectangle by center and size

1. Specify in order: set width/height first → pick centre.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 绘图/正多边形：中心 -->
### 6.13 Polygon: center — POL

1. Enter `POL`, specify the number of sides or press Enter for the displayed default.
2. Pick a center, choose `I` to inscribe or `C` to circumscribe, then specify the circle radius or pick a point.

<!-- menu: 绘图/正多边形：边 -->
### 6.14 Polygon: edge

1. Enter `POL` and the number of sides. At the center prompt, enter `E` and specify the endpoints of one edge.

<!-- menu: 绘图/椭圆 -->
### 6.15 Ellipse — EL

1. Enter `EL` and specify the two endpoints of the first axis. Alternatively enter `C`, specify the center and then one axis endpoint.
2. Specify the other semiaxis by length or point. Use `R` for a rotation about the first axis.

<!-- menu: 绘图/椭圆弧 -->
### 6.16 Elliptical arc

1. Enter `EL` then `A`. Define the axes as for an ellipse and specify start and end angles.

<!-- menu: 绘图/B 样条 -->
### 6.17 B-spline — SPL

1. Specify in order: fit points → Enter ends; U undoes, C closes.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 绘图/公切线（圆/弧） -->
### 6.18 Common tangent (circle/arc)

1. Specify in order: first circle/arc → second, picking near the desired tangent side.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 绘图/直线相切圆 + 半径 -->
### 6.19 Line tangent circle and radius

1. Specify in order: radius → tangent line → centre side/position.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 绘图/两对象相切圆 + 半径 -->
### 6.20 Two tangencies and radius

1. Specify in order: radius → first object → second, choosing the desired tangent sides.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 绘图/三对象相切圆 -->
### 6.21 Circle tangent to three objects

1. Specify in order: three tangent objects; pick sides choose among solutions.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

## 7. Dimension

<!-- menu: 标注/线性标注/对齐尺寸 -->
### 7.1 Linear dimension / Aligned dimension

1. Specify in order: first measured point → second → dimension-line position.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 标注/线性标注/水平尺寸 -->
### 7.2 Linear dimension / Horizontal dimension

1. Specify in order: two points → horizontal dimension position.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 标注/线性标注/垂直尺寸 -->
### 7.3 Linear dimension / Vertical dimension

1. Specify in order: two points → vertical dimension position.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 标注/半径 -->
### 7.4 Radius

1. Specify in order: circle/arc → label position.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 标注/直径 -->
### 7.5 Diameter

1. Specify in order: circle/arc → label position.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 标注/两线夹角 -->
### 7.6 Angle between lines

1. Specify in order: first line → second → label position.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

## 8. Modify

<!-- menu: 修改/移动 -->
### 8.1 Move — M

1. Select objects and confirm. Specify a base point and destination, or enter a displacement vector and press Enter to use that vector.

<!-- menu: 修改/复制 -->
### 8.2 Copy — CO

1. Select objects and confirm. Specify the base and destination. For multiple copies, enter `M` before the base point, then specify the base and each destination. Press Enter to finish.

<!-- menu: 修改/旋转 -->
### 8.3 Rotate — RO

1. Select objects, pick a rotation center and enter an angle. Positive angles rotate counterclockwise.
2. For a reference rotation, enter `R`. Specify the original angle by value or two points, then give the new angle.

<!-- menu: 修改/镜像 -->
### 8.4 Mirror — MI

1. Select editable objects. If the command comes first, select objects and press Enter.
2. Specify: first mirror-axis point → second → delete original Y/N.
3. Inspect the result; use Ctrl+Z to undo before retrying.

<!-- menu: 修改/缩放 -->
### 8.5 Scale — SC

1. Choose a base point and specify a positive scale factor. `2` doubles the size and `0.5` halves it.
2. For reference scaling, enter `R`, give the original length as a number or two points and enter the new length.

<!-- menu: 修改/缩放到目标宽度 -->
### 8.6 Scale to target width

1. Select editable objects. If the command comes first, select objects and press Enter.
2. Enter target width; selection bounds scale uniformly, including height.
3. Inspect the result; use Ctrl+Z to undo before retrying.

<!-- menu: 修改/偏移 -->
### 8.7 Offset — O

1. Enter `O`, enter the distance or measure between two points, pick the source and indicate the offset side.
2. At the distance prompt enter `T` to specify a point that the offset must pass through.

<!-- menu: 修改/修剪 -->
### 8.8 Trim — TR

1. Specify in order: cutting boundaries → Enter → portions to remove → Enter.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 修改/延伸 -->
### 8.9 Extend — EX

1. Specify in order: boundaries → Enter → ends to extend → Enter.
2. Click or enter values at each prompt; inspect the shape. Esc cancels unfinished input.

<!-- menu: 修改/打断 -->
### 8.10 Break — BR

1. Enter `BR` and select an object. The pick location becomes the first break point. Use `F` to specify a different first point.
2. Specify the second break point to remove the intervening portion. Enter `@` to split a line at one point.

<!-- menu: 修改/圆角 -->
### 8.11 Fillet — F

1. Enter `F`, use `R` to set the radius or `T` to choose whether to trim the edges. Select the two edges.

<!-- menu: 修改/倒角 -->
### 8.12 Chamfer — CHA

1. Enter `CHA`, use `D` to set the two distances or `T` to choose whether to trim the edges. Select the two edges.

<!-- menu: 修改/分解 -->
### 8.13 Explode — X

1. Select editable objects. If the command comes first, select objects and press Enter.
2. Split supported composites into entities.
3. Inspect the result; use Ctrl+Z to undo before retrying.

<!-- menu: 修改/编辑几何属性 -->
### 8.14 Edit geometry properties

1. Select editable objects. If the command comes first, select objects and press Enter.
2. Select one object, edit available coordinates, radius, angles or text in its properties and confirm dimensions. Use move/scale for unsupported control-point types.
3. Inspect the result; use Ctrl+Z to undo before retrying.

## 9. Settings

<!-- menu: 设置/语言 / Language -->
### 9.1 Language

1. Select the interface language. Press F1 for the corresponding manual.

<!-- menu: 设置/打印区域设置 -->
### 9.2 Print area settings

1. Set extent, scale and page layout; confirm and preview from File to check clipping.
2. Check values and confirm; Cancel does not apply the settings.

<!-- menu: 设置/捕捉设置 -->
### 9.3 Snap settings

1. Enable needed endpoints, midpoints, centres, intersections, perpendiculars and tangencies; F3 toggles object snap.
2. Check values and confirm; Cancel does not apply the settings.

Quadrant snap is on by default. Look for a diamond at the four cardinal points of a circle or at the axis ends of an ellipse. Arcs offer only points on the arc. At a point prompt, type QUA or Shift+right-click and choose Quadrant for the next point only.

For a single point, Shift+right-click or enter `END` endpoint, `MID` midpoint, `CEN` center, `QUA` quadrant, `INT` intersection, `NOD` node, `INS` text insertion or `NEA` nearest. After specifying a base point, use `PER` perpendicular or `TAN` tangent. `NON` suppresses object snap for one point. If the requested feature cannot be found, pick again.

At the first point prompt in `LINE`, enter `PER` and pick a line, circle or arc, or enter `TAN` and pick a circle or arc. The first pick selects the reference. Move the pointer to preview the line and specify the endpoint to resolve its start. For a common tangent, enter `TAN` again and pick a second circle or arc. Pick near the desired points of tangency to choose between solutions. The start must lie on the selected object, within the limits of a segment or arc. If there is no solution, try another endpoint or press Esc to cancel.

For `PAR`, pass over the reference line, then move along a parallel path from the current point and click. For `EXT`, pass over the endpoint of a line or arc, then move along the extension and click.

<!-- menu: 设置/标注样式设置 -->
### 9.4 Dimension style settings

1. Set text height, arrows and decimals; existing non-associative dimensions are not updated automatically.
2. Check values and confirm; Cancel does not apply the settings.

<!-- menu: 设置/操作日志设置 -->
### 9.5 Operation log settings

1. Set retention days and cleanup interval and confirm; expired logs are removed, so retain enough diagnostic history.
2. Check values and confirm; Cancel does not apply the settings.

<!-- menu: 设置/草图设置 -->
### 9.6 Drafting settings

1. Set display units, grid spacing, orthographic/polar modes and tracking. Units do not scale geometry; follow input prompts.
2. Check values and confirm; Cancel does not apply the settings.

<!-- menu: 设置/保存当前设置为默认设置 -->
### 9.7 Save current settings as defaults

1. Check snap, drafting, layer and dimension settings, then save as defaults; drawing content is not saved.

<!-- menu: 设置/恢复默认设置 -->
### 9.8 Restore defaults

1. Confirm default restoration and check snap/printing; entities are not deleted.

<!-- menu: 设置/极轴角度 -->
### 9.9 Polar angle

1. Enter an increment above 0 and at most 180°. F10 toggles polar mode, exclusive with orthographic mode.
2. Check values and confirm; Cancel does not apply the settings.

## 10. Help

<!-- menu: 帮助/打开操作日志目录 -->
### 10.1 Open log folder

1. Browse drawing logs by date.

<!-- menu: 帮助/详细操作说明 -->
### 10.2 Detailed user guide

1. Press F1, expand the menu contents on the left, select an item and read on the right; drag the divider to resize.
2. Enter a keyword above and press Enter for cyclic search; content follows the current CAD language.

<!-- menu: 帮助/关于 -->
### 10.3 About

Choose Help → About to see the installed KCAD version and author. Select CAD.Kambide.xyz to open the website in your default browser.

<!-- menu: 帮助/检查更新 -->
### 10.4 Check for updates

Choose Help → Check for updates to see the latest version, notes and download size. The first launch each day checks in the background. Turn this off in the same dialog. You can work offline, request a reminder or skip a release. Manual checks still show skipped versions.

Choose Update now to download. After verification, save your drawings and select Exit and install. Cancelling a save prompt stops installation. To keep the Windows portable edition, extract the new ZIP manually instead of running the standard installer.

## 11. Plugins

### 11.1 Install the geometry example

On Windows, choose Plugins → Install plugin… and select `examples/bin/geometry_plugin.dll` in the application folder. Confirm the installation. Only install plugins from trusted sources.

### 11.2 Draw and measure

1. Type `DEMO.LINE` in the command line and press Enter. Pick the start and end points. Press Esc to cancel point selection.
2. Select the new line or several curves. Type `DEMO.LENGTH` and press Enter to see the total length.

### 11.3 Remove a plugin

Choose Plugins → Uninstall plugin and select the plugin to remove. Save your drawings and restart KCAD to complete removal.

## Basic interaction and units

### Selecting objects and editing grips

Click to add to a selection, Shift+click to remove. A window drawn to the right selects enclosed objects only. A window drawn to the left also selects objects that cross its boundary. Ctrl+click overlapping objects, click again to cycle, and press Enter to accept.

At the selection prompt, `W` and `C` choose window and crossing. `WP` and `CP` are their polygon equivalents. `F` selects objects crossing a fence. For a polygon or fence, specify vertices then press Enter. Use `L` for the last object, `P` for the previous selection, `ALL` to select all, `R` to remove, `A` to add and `U` to undo a selection step.

Select editable geometry, click a blue grip and specify a new location. Drag a line endpoint to change its length or direction, or its midpoint to move it. Use the circle center to move a circle, a quadrant grip to change the radius, or a polyline vertex to adjust its position. With a grip active, press Enter to cycle through stretch, move, rotate, scale and mirror. Esc cancels. Protected toolpaths and linked source objects do not allow grip editing.

### Coordinates and distances

Enter explicit coordinates in millimetres. Confirm each entry with Enter.

- `10,20` specifies an absolute point. `@3,4` adds offsets to the previous point. `@` alone refers to the previous point.
- `50<30` uses the origin, while `@50<30` uses the previous point. Positive angles run counterclockwise from the X axis. Other formats include `30d15'20"`, `100g` and `1.57r`.
- Pick the start of a line, point in the desired direction and enter a positive distance. Alternatively enter `<45` and then `50` to lock the angle for one segment.
- Enter `FROM`, choose a temporary base point and enter `@5,0` to locate a point 5 mm to its right.
- Enter `.X`, pick a point to supply X, then specify a point or value for Y. Use `.Y` for the reverse order.

### Drafting keys

F6 cycles between static coordinates, live coordinates and relative distance and angle. F7 toggles grid display, F9 grid snap, F3 object snap, F8 ortho, F10 polar tracking and F11 object tracking. Enter `OS` for snap settings or `DS` for drafting settings.

### Command line and drafting

- Enter or Space repeats the last command when idle. F2 shows history. Choose right-click settings or enter `SHORTCUTMENU` and set it to `0` for Enter or `11` for the default menu behavior. Shift+right-click at a point prompt opens temporary snaps.
- Use `Z` with `W`, `E`, `P` or `2X` for a window, extents, previous view or double magnification. Enter `'Z` or `'P` to change the view within a command.
- Set `SNAPSTYL` to `1`. F5 or Ctrl+E cycles the isometric planes. Use `EL`, then `I`, to draw an isometric circle. Set `SNAPSTYL` back to `0` for standard drafting.
- Use `S` and a crossing window or `CP`, press Enter and specify two points to stretch vertices in the last crossing region. Shift+click several grips, release Shift and pick a base grip. Use `B` to change the base, `C` to make copies and `X` to exit.
- Ctrl+Shift+C copies with a base point. Ctrl+V asks for an insertion point. `PASTEORIG` keeps original coordinates. `PICKFIRST`, `PICKADD` and `GRIPS` control preselection, additive selection and grips.
- Use `AA` for an area from points, `O` for a curve, `A` to add and `S` to subtract. `DI` measures distances. `ID` lists point coordinates. `AR` creates rectangular or polar arrays.
