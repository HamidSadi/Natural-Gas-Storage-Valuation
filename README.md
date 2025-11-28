# 📘 Natural Gas Storage Valuation — Quantitative Research Project

This repository contains a complete quantitative model for valuing **natural gas storage contracts**, built using Python.  
The project demonstrates realistic commodity-pricing techniques used by energy trading desks (JPMorgan, Goldman Sachs, BP, Shell Trading, Vitol, Trafigura, etc).

The entire implementation is inside the Jupyter Notebook:

👉 **Natural-Gas-Storage-Valuation.ipynb**

---

# 🎯 Project Goals

### ✓ Build a forward curve from monthly natural gas prices  
### ✓ Interpolate & extrapolate prices to any date  
### ✓ Implement a storage contract valuation engine  
### ✓ Enforce real-world physical constraints  
### ✓ Provide visual analysis (cashflows + storage levels)  
### ✓ Develop an interactive Tkinter GUI for pricing scenarios  

---

# 🧩 Forward Curve Construction

The notebook loads raw monthly natural gas settlement prices and converts them into a **daily forward curve** using:

- Linear interpolation  
- +12 months forward extrapolation  
- Clean datetime handling  

This allows pricing on **any date**, even outside the observed dataset.

A utility function provides easy price lookup:

```python
estimate_price("2024-09-15")
