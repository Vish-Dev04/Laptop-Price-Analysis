# Laptop-Price-Analysis

This report presents a detailed analysis of the factors influencing laptop prices based on the provided dataset. We'll explore how specifications like company, RAM, CPU, and storage type correlate with the final price.

# 1. Data Overview
The dataset contains various attributes for over 1,000 laptops, including:

Company: Manufacturer of the laptop.

TypeName: Type of laptop (e.g., Notebook, Ultrabook, Gaming).

Ram: System memory in Gigabytes.

Weight: Weight of the laptop in kilograms.

Price_euros: The price of the laptop in Euros.

CPU_company: The manufacturer of the Central Processing Unit.

PrimaryStorageType: The type of the primary storage device (SSD, HDD).

OS: The operating system installed on the laptop.

No significant data cleaning was required as the dataset was well-structured.

# 2. Exploratory Data Analysis & Key Insights
Price Distribution
The distribution of laptop prices is right-skewed, indicating that most laptops fall into a lower price range (around 500-1200 Euros), with fewer, more expensive models extending up to 6000 Euros. The average price is approximately 1124 Euros.

Insights by Company
Premium Brands: Razer, Apple, and MSI are the most expensive brands on average, known for their high-performance gaming laptops and premium ultrabooks.

Mid-Range Brands: Dell, HP, and Lenovo offer a wide range of laptops, with average prices sitting in the middle of the market.

Budget-Friendly Brands: Acer, Asus, and HP have many models in the lower-to-mid price range.

Insights by Laptop Type
Gaming Laptops and Workstations are, on average, the most expensive types due to their powerful, specialized hardware.

Ultrabooks also command a premium price for their combination of performance and portability.

Notebooks and Netbooks are generally the most affordable options, targeting general-purpose use.

Hardware Specifications vs. Price
RAM (System Memory)
There is a clear positive correlation between the amount of RAM and the price. Laptops with more RAM are consistently more expensive. The price jump is particularly significant when moving from 8GB to 16GB and from 16GB to 32GB, reflecting the needs of gaming, content creation, and professional applications.

CPU (Processor)
Intel CPUs are found across all price ranges, from budget Celerons to high-end Core i9s. On average, laptops with Intel processors are priced slightly higher than those with AMD.

AMD processors are also widely available, often providing a competitive price-to-performance ratio in the budget and mid-range segments.

Storage
SSD (Solid State Drive): Laptops with SSDs are significantly more expensive than those with HDDs. This is due to the superior speed and responsiveness of SSD technology.

Hybrid Storage: Laptops with a combination of SSD and HDD (Hybrid) are also priced at a premium, offering both speed for the OS and capacity for data.

HDD (Hard Disk Drive): Laptops equipped only with HDDs are typically the most affordable.

Operating System vs. Price
Laptops running macOS and Windows 10 tend to be the most expensive. Models sold with Linux or No OS are generally cheaper, as they reduce licensing costs for the manufacturer.

# 3. Correlation of Features
A correlation heatmap reveals the relationships between numerical features:

RAM has one of the strongest positive correlations with price.

Screen dimensions (ScreenW, ScreenH) also show a strong positive correlation with price, as higher resolution displays are more expensive.

Weight has a moderate positive correlation with price, which might seem counterintuitive. However, this is because high-performance (and more expensive) components found in gaming laptops and workstations tend to be heavier.

# 4. Conclusion
The analysis confirms that several key factors drive laptop prices:

Brand & Type: Premium brands (Razer, Apple) and specialized types (Gaming, Workstation) command the highest prices.

RAM: More RAM directly translates to a higher price.

Storage: SSDs are a primary driver of increased cost compared to traditional HDDs.

CPU & GPU: High-performance processors and dedicated graphics cards significantly increase the price.

Screen Quality: High-resolution screens, especially with features like IPS panels and touchscreens, contribute to a higher cost.

For consumers, the ideal laptop represents a trade-off between these features and their budget. For manufacturers, this analysis highlights the component choices that have the most substantial impact on a laptop's final market price.
