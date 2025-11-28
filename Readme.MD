# PayFlex – Fintech Dashboard (Dark UI)

**Name:** Navraj Amgai  
**Roll No.:** 2501730493  
**Course:** B.Tech AI/ML  
**Section:** G  

---

## 1. Project Title & Theme

**Project Title:** PayFlex – Fintech Dashboard  

PayFlex is a beginner-friendly, dark-themed fintech dashboard built using only **HTML** and **CSS**.  
The landing page showcases supported payment methods, core features, workflow steps, basic analytics, and pricing plans in a clean and modern layout.

---

## 2. Sections Implemented

### 2.1 Header

- Simple top navigation bar.  
- Contains links to: **Home, Features, Pricing, Analytics, Support**.  
- Uses flexbox to align logo and navigation items in a single row.

### 2.2 Supported Payment Methods

- A horizontal row of popular payment logos such as **Visa, Mastercard, GPay, PayPal**, etc.  
- Icons are displayed using external image/icon URLs.  
- Layout is responsive so logos wrap on smaller screens.

### 2.3 Features Section

- Three feature cards are displayed side by side on larger screens:  
  - **Secure Transactions**  
  - **API Integration**  
  - **Mobile App**  
- Each card includes an icon, title, and short supporting text.  
- Dark UI cards use border radius and box-shadow for a modern look.

### 2.4 How It Works

- A simple **three-step workflow** explaining how PayFlex works:  
  1. **Sign Up**  
  2. **Connect Accounts**  
  3. **Start Transacting**  
- Steps are shown as small cards/blocks with icons and titles.

### 2.5 Analytics Table

- A minimal analytics/transactions table with **3 rows**.  
- Columns included: **ID, Merchant, Amount, Status**.  
- Styled to match the dark theme while staying readable.

### 2.6 Pricing Section

- Pricing cards for three plans:  
  - **Basic (Free)**  
  - **Pro**  
  - **Enterprise**  
- Each card shows plan name, price, and a short list of features.  
- Cards use flexbox and responsive wrapping for smaller screens.

### 2.7 Footer

- A minimal footer at the bottom of the page.  
- Contains the current year and a simple copyright line.

---

## 3. Breakpoints & Layout Techniques

### 3.1 Breakpoints

- Main responsive breakpoint at **600px** width.  
- Below 600px:
  - Logo row and payment methods **wrap**.
  - Feature cards, workflow steps, and pricing cards **stack vertically**.
  - Analytics table remains scrollable/readable on small screens.

### 3.2 Layout Techniques Used

- **Flexbox**:
  - For header navigation alignment.
  - For payment logo row.
  - For feature cards, workflow steps, and pricing cards.  
- **Responsive flex-wrapping**:
  - Cards wrap onto new lines on smaller screens, creating a grid-like layout.  
- **Dark UI styling**:
  - Uses background gradients / solid dark colors.
  - `box-shadow` and `border-radius` on cards for depth and separation.  
- **Icons**:
  - External icons/images used (e.g., from Flaticon or similar CDNs).

---

## 4. How to Run the Project

### 4.1 Open Locally

1. Download or clone the project folder.  
2. Ensure the following files are in the **same directory**:
   - `index.html`
   - `style.css`
3. Double-click `index.html`  
   or open it in your browser using **Chrome** (recommended) or any modern browser.

### 4.2 Optional: Host on GitHub Pages

1. Push this project to a GitHub repository.  
2. Go to **Settings → Pages** in your repository.  
3. Under **Source**, select the branch (e.g., `main`) and root folder, then save.  
4. After a few minutes, your project will be live at:  

   `https://your-username.github.io/your-repo-name/`

---