import pandas as pd
import numpy as np
import plotly.express as px

data = {
    'Product_ID': [
        'P101', 'P102', 'P103', 'P104', 'P105',
        'P106', 'P107', 'P108', 'P109', 'P110',
        'P111', 'P112', 'P113', 'P114', 'P115',
        'P116', 'P117', 'P118', 'P119', 'P120'
    ],

    'Category': [
        'Electronics', 'Clothing', 'Groceries', 'Electronics', 'Furniture',
        'Clothing', 'Groceries', 'Furniture', 'Electronics', 'Groceries',
        'Electronics', 'Furniture', 'Clothing', 'Groceries', 'Electronics',
        'Furniture', 'Clothing', 'Groceries', 'Electronics', 'Furniture'
    ],

    'Inventory_Level': [
        50, 20, 15, 80, 10,
        60, 5, 100, 25, 8,
        45, 70, 18, 12, 90,
        40, 22, 6, 65, 30
    ],

    'Units_Sold': [
        200, 150, 300, 250, 90,
        170, 350, 70, 220, 400,
        260, 110, 190, 330, 280,
        95, 175, 360, 240, 130
    ],

    'Demand': [
        180, 140, 320, 240, 100,
        160, 360, 80, 210, 390,
        250, 120, 185, 340, 270,
        105, 165, 370, 230, 125
    ],

    'Reorder_Point': [
        30, 25, 20, 40, 15,
        35, 10, 50, 20, 12,
        28, 30, 20, 18, 45,
        22, 18, 12, 35, 25
    ]
}

df = pd.DataFrame(data)

df['Stock_Out'] = np.where(
    df['Inventory_Level'] <= df['Reorder_Point'],
    'Yes',
    'No'
)

conditions = [
    (df['Inventory_Level'] < df['Reorder_Point']),
    (df['Inventory_Level'] > (df['Reorder_Point'] * 2))
]

choices = ['Low Stock', 'Overstock']

df['Inventory_Status'] = np.select(
    conditions,
    choices,
    default='Optimal'
)

top_products = df.groupby('Product_ID')['Units_Sold'].sum().sort_values(ascending=False).head(10)

category_inventory = df.groupby('Category')['Inventory_Level'].sum().reset_index()

low_stock = df[df['Inventory_Status'] == 'Low Stock']

overstock = df[df['Inventory_Status'] == 'Overstock']

df['Reorder_Quantity'] = np.where(
    df['Inventory_Level'] < df['Reorder_Point'],
    (df['Reorder_Point'] * 2) - df['Inventory_Level'],
    0
)

print("\nSTOCK-OUT ANALYSIS")
print(df[['Product_ID', 'Stock_Out']])

print("\nINVENTORY STATUS ANALYSIS")
print(df[['Product_ID', 'Inventory_Status']])

print("\nLOW-STOCK PRODUCTS DETECTION")
print(low_stock[['Product_ID', 'Inventory_Level']])

print("\nOVERSTOCK ANALYSIS")
print(overstock[['Product_ID', 'Inventory_Level']])

print("\nREORDER SUGGESTIONS")
print(df[['Product_ID', 'Reorder_Quantity']])

print("\nTOP-SELLING PRODUCTS ANALYSIS")
print(top_products)

print("\nCATEGORY-WISE INVENTORY ANALYSIS")
print(category_inventory)

stockout_count = df['Stock_Out'].value_counts()

fig1 = px.pie(
    names=stockout_count.index,
    values=stockout_count.values,
    title='Stock-Out Pie Chart'
)

fig1.show()

inventory_status_count = df['Inventory_Status'].value_counts()

fig2 = px.bar(
    x=inventory_status_count.index,
    y=inventory_status_count.values,
    title='Inventory Status Bar Graph',
    labels={'x': 'Inventory Status', 'y': 'Count'},
    text=inventory_status_count.values
)

fig2.show()

fig3 = px.bar(
    x=top_products.index,
    y=top_products.values,
    title='Top Selling Products Graph',
    labels={'x': 'Product ID', 'y': 'Units Sold'},
    text=top_products.values
)

fig3.show()

fig4 = px.bar(
    category_inventory,
    x='Category',
    y='Inventory_Level',
    title='Category-wise Inventory Chart',
    text='Inventory_Level'
)

fig4.show()

stock_data = {
    'Status': ['In Stock', 'Stock-Out'],
    'Count': [
        len(df[df['Stock_Out'] == 'No']),
        len(df[df['Stock_Out'] == 'Yes'])
    ]
}

stock_df = pd.DataFrame(stock_data)

fig5 = px.bar(
    stock_df,
    x='Status',
    y='Count',
    title='Stock Availability Graph',
    text='Count'
)

fig5.show()

print("\nOVERALL PROJECT RESULT")
print("Retail Inventory Optimization Analysis Completed Successfully")
print("Total Products:", len(df))
print("Low Stock Products:", len(low_stock))
print("Overstock Products:", len(overstock))
