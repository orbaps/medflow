# MedFlow Implementation Walkthrough

I have successfully built **MedFlow**, a multi-role medicine inventory and supply-chain dashboard.

## Features Implemented

### 1. Role-Based Architecture
- **Role Switcher**: Located in the top right, allowing instant switching between `Super Admin`, `Hospital`, `Retailer`, and `Patient` views.
- **Dynamic Layout**: 
  - **Sidebar**: Adapts navigation items based on the selected role. Hidden for Patients.
  - **Top Bar**: Shows role-specific titles and search placeholders.

### 2. Dashboards
- **Super Admin**:
  - Network KPIs (Hospitals, Retailers, Risk).
  - Recharts Bar Chart showing Expiry & Stock Risk by Hospital.
  - Activity Feed showing system-wide events.
- **Hospital**:
  - Inventory Table with filtering by department.
  - Side Drawer for detailed batch view.
  - Risk Radar highlighting critical low stock and expiring batches.
  - **AI Forecast**: Real-time demand prediction using LightGBM model (Wormhole d9aKaK). Displays trend percentage and predicted weekly demand.
- **Retailer**:
  - Stock Table with visual stock level bars.
  - Incoming Orders management (Confirm, Dispatch).
  - Sales KPIs.
- **Patient**:
  - Consumer-friendly search interface.
  - Availability cards with distance and stock status.
  - Safety guidance.

### 3. Tech Stack
- **React + TypeScript**: For robust component logic and type safety.
- **Tailwind CSS v4**: For modern, responsive styling.
- **Recharts**: For data visualization.
- **Lucide React**: For consistent iconography.
- **Mock Data**: Comprehensive in-memory dataset with realistic relationships.

## How to Run

1. Navigate to the project directory:
   ```bash
   cd medflow
   ```
2. Install dependencies (if not already done):
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Open the link shown in the terminal (usually `http://localhost:5173`).

## Verification
- The build passed successfully (`npm run build`).
- All components are typed and lint-free.
