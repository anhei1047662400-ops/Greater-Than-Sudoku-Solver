# Greater-Than-Sudoku-Solver
A Greater Than Sudoku Solver is a program for solving Greater Than Sudoku puzzles, applicable to standard 9×9 Greater Than Sudoku.


## 操作方式说明 / Operation Guide

### 1. 选中与取消选中 / Select & Deselect
**** 点击 9×9 棋盘任意方格即可选中该格，选中格会高亮显示，底部面板显示“当前选中：第 X 行，第 Y 列”。点击棋盘和操作面板以外的空白区域即可取消选中，底部面板变为“当前选中：未选择（请点击上方格子）”，并隐藏操作按钮。  
**** Click any cell on the 9×9 board to select it. The selected cell is highlighted, and the bottom panel shows “Selected: Row X, Column Y.” Click any blank area outside the board and panel to deselect. The panel then shows “No cell selected (请点击上方格子)” and hides the editing buttons.

### 2. 编辑数字 / Edit Numbers
**** 选中格子后，点击底部数字按钮 1–9 即可填入数字；再次点击当前已选中的数字，可将其清除为空白。  
**** After selecting a cell, click a number button 1–9 to enter it. Click the currently active number again to clear the cell.

### 3. 编辑大小符号 / Edit Comparison Signs
**** 面板会根据格子位置显示可用的方向按钮：四个角显示 2 个方向，边缘非角显示 3 个方向，中间格显示 4 个方向（↑ ↓ ← →）。点击方向按钮会在“无 → `<` 或 `^` → `>` 或 `v`”之间循环切换。  
**** The panel shows only valid direction buttons for the selected cell: 2 directions for corner cells, 3 for edge cells, and 4 for inner cells (↑ ↓ ← →). Clicking a direction button cycles through “None → `<` or `^` → `>` or `v`.”

**符号含义 / Sign meanings：**
- 左右方向：`<` 表示左小右大；`>` 表示左大右小。  
  Left/right: `<` means left is smaller than right; `>` means left is greater than right.
- 上下方向：`^` 表示上小下大；`v` 表示上大下小。  
  Up/down: `^` means upper is smaller than lower; `v` means upper is greater than lower.

### 4. 求解与终止 / Solve & Stop
**** 点击【求解】后，系统会先清除上一次的红色答案，保留黑色提示数与符号；按钮变为【终止求解】，其他操作被锁定，顶部显示循环动画“正在进行求解.”→“..”→“...”。求解完成后，答案以红色数字显示，按钮恢复为【求解】。若点击【终止求解】，后台计算立即停止，盘面恢复为求解前的初盘，按钮恢复为【求解】。若无解，顶部一行标签会显示错误信息，盘面恢复初盘，不弹出对话框。  
**** Click **求解**. The app first clears previous red answers while keeping black givens and signs. The button changes to **终止求解**, all other controls are locked, and the top bar shows a looping animation “Solving.” → “..” → “...”. When finished, answers appear in red and the button returns to **求解**. Clicking **终止求解** immediately terminates computation and restores the initial board, with the button returning to **求解**. If no solution exists, a one-line message appears at the top and the board is restored; no pop-up dialog is used.

### 5. 保存与读取历史 / Save & Load History
**** 点击【保存】会以当前时间生成一条历史存档并保存在浏览器本地，最多保留最近 30 条。红色求解答案不会被保存，只保存黑色提示数和所有大小符号。点击【读取】会显示历史存档列表，点击任意时间条目即可载入；条目右侧的“删除”可删除该存档，右上角“✕”可关闭列表。  
**** Click **保存** to store the current board as a timestamped history record in browser local storage, keeping up to the latest 30 records. Red solved answers are not saved; only black givens and all comparison signs are saved. Click **读取** to show the history list. Click any timestamp to load that board. Click “Delete” on an item to remove it, or “✕” at the top-right to close the list.

### 6. 清空 / Clear
**** 点击【清空】会清除所有数字和大小符号，恢复空白棋盘。  
**** Click **清空** to remove all numbers and comparison signs and restore an empty board.

### 7. 颜色与设备适配 / Colors & Device Support
**** 黑色粗体数字为手动输入的提示数，红色粗体数字为求解结果。页面支持电脑和手机自适应，手机端棋盘与操作面板会自动缩放。  
**** Black bold numbers are user-entered givens; red bold numbers are solver results. The page is responsive for desktop and mobile, and the board and panel automatically scale on phones.

