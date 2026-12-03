# 校园跑腿平台 · 任务F（前端2：详情 / 我的 / 钱包 / 后台）

## 在线预览（公网）

**https://zy1134825373-cmyk.github.io/campus-errand/**

GitHub Pages 部署，无 workbuddy 痕迹，任何人可直接访问。

## 运行

```bash
npm install
npm run dev      # 本地 http://localhost:5173
npm run build    # 产出 dist/
```

## 交付物

任务 F 共 **11 个文件**（4 页 + 7 组件）：

| 类型 | 文件 |
|---|---|
| 页面 | `pages/TaskDetailPage.tsx`（详情+投标+评价+申诉）、`pages/MyPage.tsx`（双 Tab）、`pages/WalletPage.tsx`（3 卡+流水+充值）、`pages/AdminPage.tsx`（4 KPI+图表+纠纷） |
| 组件 | `components/task/StatusStepper.tsx`、`TaskTimeline.tsx`、`BidList.tsx`、`ReviewModal.tsx`、`components/admin/DailyTrendChart.tsx`、`CategoryPie.tsx`、`DisputeTable.tsx` |

另含 `App.tsx` 4 路由接线、`api.ts` F 区段 10 个封装。

## 说明

- **无路由库**：用 `location.hash` 派发（`#/my`、`#/tasks/101`…），GitHub Pages 子路径下刷新不会 404。
- **走 mock 数据**：联调时把 `src/services/api.ts` 的 `USE_MOCK` 改为 `false` 即连真实后端。
- **待后端补齐**：5 个接口详见《接口清单-前后端对齐.md》。
- **演示身份切换**：顶栏下拉可切换 需求方/跑腿员/管理员，看三角色按钮裁剪。

## 合并步骤

F 的 11 文件 + `App.tsx` 路由 + `api.ts` F 区段，可直接搬入团队仓库 `frontend/src/` 对应位置。
`types.ts` / common / layout / `AuthContext` / `useApi` 属 E 范围，本仓库为演示脚手架，E 落地后替换。
