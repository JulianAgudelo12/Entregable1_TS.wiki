## 🚀 Key Features  

### 🔍 Filtering System  
The filtering system allows users to efficiently search for products based on different criteria, including:  
- **Name**: Search by product name.  
- **Brand**: Filter by brand.  
- **Price Range**: Set a minimum and maximum price to match a specific budget.  

This functionality enhances navigation and helps users find products more easily.

***This section is being implemented in Computercontroller.php (line 22) and AdminComputerController.php (line 25) using Utilities/ComputerHelper.php. Retrieving the data from the views: 'computer.index.' (line 11-17) and 'admin.comuter.index' (line 24-42)***

---

### 🔄 Comparison System  
Users can select multiple products of interest and access a comparison interface. This feature allows them to:  
- View selected products side by side.  
- Analyze differences to make a better purchasing decision.  
- Compare key features such as brand, type, description, and price.  

This helps customers choose the most suitable product for their needs.

***This section is being implemented in Computercontroller.php (line 38-53). Retrieving the data from the views: 'computer.index.' (line 30-33) and returning a new view: 'computer.compare'***

---

### 🤖 AI Assistant (In Development)  
An **AI-powered assistant** is being developed to evaluate whether a computer is suitable for the intended use. This assistant will:  
- Analyze the technical specifications of the device.  
- Assess if it meets the requirements for specific tasks (office work, gaming, design, etc.).  
- Provide recommendations based on expected performance.  

Although this functionality is not fully implemented yet, users can preview how it will work in future versions.  

***This section is retrieving data from 'computer.show' (line 59-61)***

  
