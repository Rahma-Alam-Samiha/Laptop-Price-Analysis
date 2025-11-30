# Business Report - Laptop Market Analysis (d3)

## Executive Summary

This report summarizes statistical findings and business insights from the laptop dataset (n=781). It includes:
- Statistical tests: ANOVA (brand effect), Chi-square (brand vs GPU), and OLS regression
- Business KPIs: Price segmentation, Value Index, Overpriced/Bargains
- Practical recommendations for sellers and buyers


## Key Metrics
- Rows analyzed: **781**
- Average price: **1960.43**
- Median price: **1699.90**
- Top 3 brands by avg price: Razer, Samsung, Dell
- Bottom 3 brands by avg price: Acer, Hp, Deep Gaming

## Top 10 Value Picks
1. **Deep Gaming Nubian 15 Intel Core i7-13700H/64GB/1TB SSD/RTX 3050/15.6"** - Deep Gaming - Price: 1497.00 - ValueIndex: 0.0741
2. **Deep Gaming Nubian 15 Intel Core i7-13700H/64GB/2TB SSD/RTX 3050/15.6"** - Deep Gaming - Price: 1615.00 - ValueIndex: 0.0699
3. **Deep Gaming Nubian 17 Intel Core i7-13700H/64GB/1TB SSD/RTX 3050/17.3"** - Deep Gaming - Price: 1639.01 - ValueIndex: 0.0677
4. **MSI Modern 14 A10RAS-1049XES Intel Core I7-10510U/32GB/1TB SSD/MX330/14"** - Msi - Price: 840.84 - ValueIndex: 0.0654
5. **MSI Pulse GL76 11UEK-038XES Intel Core i7-11800H/32GB/1TB SSD/RTX 3060/17.3"** - Msi - Price: 1138.23 - ValueIndex: 0.0571
6. **Acer Nitro 5 AN515-57-505V Intel Core i5-11400H/16GB/512GB SSD/RTX 3050Ti/15.6"** - Acer - Price: 666.69 - ValueIndex: 0.0570
7. **MSI Prestige 15 A11SCS-032XES Intel Core i7-1185G7/32GB/1TB SSD/GTX 1650Ti/15.6"** - Msi - Price: 1014.19 - ValueIndex: 0.0562
8. **MSI Prestige 15 A10SC-293XES Intel Core i7-10710U/32GB/1TB SSD/GTX 1650/15.6"** - Msi - Price: 1014.54 - ValueIndex: 0.0561
9. **MSI Modern 14 B11SB-420XES Intel Core i7-1165G7/32GB/1TB SSD/MX450/14"** - Msi - Price: 997.74 - ValueIndex: 0.0551
10. **MSI Prestige 15 A11SCX-409XES Intel Core i7-1185G7/32GB/1TB SSD/GTX 1650/15.6"** - Msi - Price: 1040.54 - ValueIndex: 0.0547

## Overpriced Listings (top examples)
1. HP ZBook Studio G8 Intel Core i7-11850H/16GB/512GB SSD/RTX A3000/15.6" | Brand: Hp | Price: 5368.77 | Predicted: 3181.47 | Residual: 2187.30
2. Lenovo Legion PRO 7 16IRX8H-566 Intel Core i9-13900HX/32GB/1TB SSD/RTX 4080/16'' (PT) | Brand: Lenovo | Price: 5018.14 | Predicted: 3227.33 | Residual: 1790.81
3. Lenovo ThinkBook 16p AMD Ryzen 7 5800H/16GB/512GB SSD/RTX 3060/16" | Brand: Lenovo | Price: 2787.22 | Predicted: 1337.06 | Residual: 1450.16
4. Lenovo Legion Pro 7 16IRX8H Intel Core i9-13900HX/32GB/1TB SSD/RTX 4080/16" | Brand: Lenovo | Price: 4580.73 | Predicted: 3227.33 | Residual: 1353.40
5. MSI Raider GE78HX 13VH-065ES Intel Core i9-13950HX/32GB/2TB SSD/RTX 4080/17" | Brand: Msi | Price: 7150.47 | Predicted: 5809.18 | Residual: 1341.29
6. Razer Blade 17 4K 144Hz Intel Core i9-12900H/32GB/1TB SSD/RTX 3070Ti/17.3" | Brand: Razer | Price: 4499.99 | Predicted: 3228.65 | Residual: 1271.34
7. ASUS ROG Flow Z13 2022 GZ301ZE-LD219W Intel Core i9-12900H/16GB/1TB SSD/RTX 3050Ti/13.4" Táctil | Brand: Asus | Price: 3999.00 | Predicted: 2810.19 | Residual: 1188.81
8. ASUS ROG Zephyrus Duo 16 GX650RX-LO162W AMD Ryzen 9 6900HX/64GB/4TB SSD/RTX 3080 Ti/16" | Brand: Asus | Price: 3999.00 | Predicted: 2982.87 | Residual: 1016.13
9. MSI Raider GE67HX 12UHS-030ES Intel Core i7-12800HX/32GB/1TB SSD/RTX 3080Ti/15.6" | Brand: Msi | Price: 3799.00 | Predicted: 2791.63 | Residual: 1007.37
10. MSI Raider GE67HX 12UGS-024ES Intel Core i7-12800HX/32GB/1TB SSD/RTX 3070Ti/15.6" | Brand: Msi | Price: 2999.00 | Predicted: 1995.71 | Residual: 1003.29

## Recommendations

Recommendations - Sellers:
1. Stock more mid-range gaming laptops (high Value_Index) and highlight them in promotions.
2. Price-check listings flagged as overpriced (Residual > threshold) to reduce time-on-market.
3. Use top value list for "Best value" marketing.

Recommendations - Buyers:
1. Use Value_Index top picks for best performance-per-dollar.
2. Beware models with average specs but premium brand markup - OLS shows brand premiums.
3. For budget builds, consider the bottom-tier brands which often offer good specs for price.
