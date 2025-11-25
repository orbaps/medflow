# MedFlow - Intelligent Supply Chain Network

MedFlow is a comprehensive healthcare supply chain management system designed to connect Patients, Hospitals, Retailers, and Super Admins into a unified, real-time network. It leverages AI for demand forecasting and ensures critical medicines are always available where needed.

## 🚀 Key Features

### 🏥 Hospital Dashboard
- **Inventory Management**: Real-time tracking of medicine batches across departments (ICU, Emergency, Pharmacy).
- **Smart Procurement**: One-click reordering from connected retailers.
- **Risk Radar**: Instant alerts for critical low stock and expiring medicines.
- **Disease Forecast**: AI-driven predictions mapping seasonal diseases (e.g., Dengue) to required medicine stocks.

### 💊 Retailer Hub
- **Order Management**: Manage incoming orders from hospitals with status tracking (New -> Confirmed -> Dispatched -> Delivered).
- **Sales Analytics**: Visual profit/loss graphs and transaction history.
- **Inventory Control**: Track stock levels and expiry dates.

### 👤 Patient Portal
- **Medicine Search**: Find nearest hospitals or retailers stocking specific medicines.
- **Appointment Booking**: Book consultations with hospitals.
- **History**: View past appointments and medical history.

### ⚡ Super Admin Control Tower
- **Network Oversight**: View aggregated data across all hospitals and retailers.
- **Supply Chain Visualization**: Track active orders moving through the network.
- **AI Demand Aggregation**: Network-wide demand forecasting to prevent shortages.
- **Audit Log**: Complete system-wide activity trail for compliance and security.

## 🛠️ Technology Stack
- **Frontend**: React 18, TypeScript, Vite
- **Styling**: Tailwind CSS (v4)
- **State Management**: React Context API + useReducer
- **Charts**: Recharts
- **Icons**: Lucide React
- **Date Handling**: date-fns

## 📦 Installation & Setup

1.  **Clone the repository**
    ```bash
    git clone https://github.com/yourusername/medflow.git
    cd medflow
    ```

2.  **Install dependencies**
    ```bash
    npm install
    ```

3.  **Run the development server**
    ```bash
    npm run dev
    ```

4.  **Build for production**
    ```bash
    npm run build
    ```

## 🧪 Mock Data & Testing
The application comes pre-populated with realistic mock data to demonstrate all features immediately:
- **3 Hospitals** (CityCare, St. Mary's, Metro Specialty)
- **3 Retailers** (MedPlus, PharmaCity, HealthKart)
- **2 Patients** (John Doe, Jane Smith)
- **Historical Data**: Orders, Transactions, and Logs spanning the last 30 days.

**To switch roles:** Use the dropdown in the top-right corner (for Admins) or the floating selector (for Patients).

## 🔮 Future Roadmap
- [ ] Integration with real IoT sensors for cold chain monitoring.
- [ ] Blockchain-based ledger for immutable transaction history.
- [ ] Mobile application for patients and delivery drivers.

---
*Built for Avishkar 2025*
