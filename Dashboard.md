# Dashboard Page

The Dashboard Page is the main page of the dashboard section of the application. It provides an overview of the sales data and other relevant information.

### Features
**Sales Data:** The Dashboard Page displays the sales data for the selected time range. The data is fetched using the `useGetSalesTrendData` query from the useStoreData hook.
**Sales Trend:** The page also shows the sales trend over time. The data is fetched using the `useGetSalesTrendData` query from the `useStoreData` hook.

**Hydration Boundary:** To improve performance and prevent hydration errors, the page wraps the `DashboardContainer` component with the `HydrationBoundary` component from the _@tanstack/react-query_ library. The state prop of the `HydrationBoundary` component is set to the result of `dehydrate(queryClient)` to pass the query client state to the boundary.

**Usage:**
To use the Dashboard Page, you need to provide the `searchParams` prop with the `range` parameter. The `range` parameter specifies the time range for which the sales data should be displayed. If the `range` parameter is not provided, the default value of `SalesDataRange.ALL_TIME` is used.