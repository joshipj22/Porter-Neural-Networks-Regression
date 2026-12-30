# Porter-Neural-Networks-Regression
Training a regression model that will do the delivery time estimation using Neural Network

# Dataset Explanation: Porter Data

Each row in this dataset corresponds to a unique delivery, and each column represents a feature critical in predicting delivery times. The dataset 'Porter Data' includes the following variables:

**market_id:** An integer ID indicating the market area of the restaurant.

**created_at:** Timestamp of when the order was placed.

**actual_delivery_time:** Timestamp of when the order was delivered.

**store_primary_category:** Category classification of the restaurant.

**order_protocol:** Numeric code representing the mode of order placement (e.g., through Porter, direct call, pre-booking, third-party platform).

**total_items_subtotal:** A combined feature detailing the total number of items in the order and the final price of the order before taxes and fees.

**num_distinct_items:** Count of different items in the order.

**min_item_price:** Price of the least expensive item in the order.

**max_item_price:** Price of the most expensive item in the order.

**total_onshift_dashers:** Number of delivery partners on duty when the order was placed.
total_busy_dashers: Number of delivery partners busy with other tasks at the order placement time.
total_outstanding_orders: Total count of orders pending at the time.
