# Ola-Ride-Analytics-Dashboard | Power BI

A comprehensive Power BI dashboard analysing 50,000 Ola cab bookings across Bengaluru for January 2024, built to uncover operational insights around ride performance, revenue, vehicle utilisation, and cancellation behaviour.

📊 Dashboard Pages
PageDescriptionOverallHigh-level KPIs, booking status distribution, and daily ride volume trendVehicle TypeRevenue, ride distance, and acceptance time broken down by vehicle categoryRevenuePayment method split, top customers by value, and CTAT vs VTAT trendsCancellationDriver & customer cancellation reasons, incomplete rides analysis by vehicle

📁 Dataset

Source: Bengaluru Ola Booking Data (CSV)
Records: 50,000 bookings
Period: January 1 – January 31, 2024
Key Fields:

Booking ID, Customer ID, Vehicle Type
Booking Status — Success / Cancelled by Driver / Cancelled by Customer / Incomplete
Booking Value (₹), Ride Distance (km)
Payment Method — Cash, UPI, Wallet, Card
Avg CTAT (Customer Time to Accept), Avg VTAT (Vehicle Time to Accept)
Cancellation Reason (Driver & Customer)




🔑 Key Metrics
MetricValueTotal Bookings50,000Total Booking Value₹34.27 MillionSuccessful Rides33,480 (66.97%)Cancelled by Driver9,610 (19.22%)Cancelled by Customer3,800 (7.60%)Incomplete Rides3,110 (6.21%)

💡 Key Insights

Driver cancellations are the biggest operational issue — nearly 1 in 5 rides is cancelled by a driver, primarily due to distance preference mismatches
Revenue is evenly distributed across all 4 payment methods (Cash, UPI, Wallet, Card), each contributing ~25%
All 7 vehicle types contribute approximately 14% of total revenue each, indicating a well-balanced fleet
Top driver cancellation reason: Ride exceeding permitted distance (26.14%)
Top customer cancellation reason: Driver not moving towards pickup (20.87%)
Prime Plus recorded the highest cancellations across both driver and customer categories


🛠️ Tools & Technologies

Power BI Desktop — Data modelling, DAX measures, dashboard design
DAX — Custom KPI calculations and aggregations
Microsoft Excel / CSV — Source data preparation
