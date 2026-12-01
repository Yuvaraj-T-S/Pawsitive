# Pawsitive 

Pawsitive is a pet-supplies e-commerce web application that brings pet shopping and basic veterinary appointment booking together in one place. Users can browse pet food, treats, and accessories, manage a wishlist and shopping cart, place an order using guest checkout, and request a veterinary appointment.

**Live Demo:** https://pet-app-rosy.vercel.app/  
**Repository:** https://github.com/Yuvaraj-T-S/Pawsitive

## Features

### Online Pet Store
- Browse a catalogue of pet food, treats, and accessories.
- Filter products by category.
- Search products by name or category.
- View product images, prices, ratings, and review counts.
- Add products to the shopping cart.
- Increase or decrease item quantities and view the cart total.

### Wishlist
- Save and remove favourite products.
- Keep wishlist items between visits using browser `localStorage`.

### Checkout and Order Records
- Guest checkout using the customer's name and email address.
- Generate a unique order reference.
- Store order line items in the Supabase `purchases` table.
- Display recent order activity on the current device.

### Veterinary Appointments
- Browse available services, including check-ups, vaccinations, dental cleaning, grooming, and emergency consultations.
- Select a date and an available 30-minute appointment slot.
- Prevent Sunday bookings.
- Check existing appointment slots through Supabase.
- Save appointment details and show the booking in local activity history.

### Interface
- Responsive layout for different screen sizes.
- Product imagery with fallback icons.
- Clear navigation between Shop, Wishlist, Vet Care, and My Activity.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure, forms, and content |
| CSS3 | Styling, layout, responsive design, and visual states |
| JavaScript (Vanilla) | Product rendering, search, filtering, cart, wishlist, checkout, and appointment interactions |
| Supabase | Cloud database and browser-side data access |
| PostgreSQL | Relational database tables, constraints, indexes, and row-level security |
| Supabase JavaScript Client | Connects the frontend to Supabase |
| Google Fonts | DM Sans and Bricolage Grotesque typography |
| Unsplash | Product and hero imagery |
| Vercel | Live deployment |

## Project Structure

```text
Pawsitive/
├── index.html     # Main application markup and JavaScript
├── styles.css     # Application styles and responsive layout
├── schema.sql     # Supabase database tables, indexes, and policies
└── README.md      # Project documentation
```

## Getting Started

### Prerequisites

- A modern web browser.
- A local development server, such as the VS Code Live Server extension or Python.
- A Supabase account and project for order and appointment functionality.

### 1. Clone the repository

```bash
git clone https://github.com/Yuvaraj-T-S/Pawsitive.git
cd Pawsitive
```

### 2. Configure Supabase

1. Create a project at [Supabase](https://supabase.com/).
2. Open the project's **SQL Editor**.
3. Copy the contents of `schema.sql` into a new SQL query and run it.
4. In Supabase, open **Project Settings → API** and copy the Project URL and publishable (or legacy `anon`) key.
5. In `index.html`, locate the Supabase configuration near the beginning of the JavaScript section and set your project's values:

```javascript
const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY";

const db = supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
```

The application uses the browser-accessible publishable/anon key. **Never put a Supabase `service_role` or secret key in frontend code.** Keep Row Level Security enabled and review the policies in `schema.sql` before using the project with real customer data.

### 3. Run the application locally

The project does not require a Node.js build step. From the project directory, start a local server using either option below.

**Option A — Python**

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

**Option B — VS Code Live Server**

1. Open the project folder in Visual Studio Code.
2. Install the **Live Server** extension if it is not already installed.
3. Right-click `index.html` and choose **Open with Live Server**.

### 4. Try the application

- Browse products and test category filters and search.
- Add products to the cart and adjust quantities.
- Add products to the wishlist.
- Complete a test checkout with a name and email.
- Open **Vet care**, choose a date, and select an available appointment slot.
- Open **My activity** to view activity recorded in the current browser.

## Database

`schema.sql` creates two tables:

- **`purchases`** — stores customer contact details, order reference, product, category, quantity, unit price, total, and creation timestamp.
- **`appointments`** — stores customer and pet details, selected service, appointment date and time, notes, status, and creation timestamp.

The schema enables Row Level Security, adds insert policies for guest checkout and appointment booking, and restricts browser reads of appointment records to the date and time columns needed to display availability. A partial unique index prevents more than one active booking for the same date and time.

Run the SQL script in your own Supabase project before testing database-backed features.

## Notes and Limitations

- This is a frontend application; it does not include a separate Node.js/Express backend.
- Checkout records an order in the database; no online payment gateway is integrated.
- Wishlist and the **My Activity** history are stored in the browser's `localStorage`, so they are specific to that browser/device.
- Product information is currently maintained in a JavaScript array in `index.html`.
- Product and hero images are loaded from Unsplash, and fonts are loaded from Google Fonts. An internet connection is required for these external assets and the Supabase CDN/client.
- The appointment interface checks availability before submission. The database unique index is the final protection against two users booking the same slot at nearly the same time.

## Deployment

The application can be deployed as a static site using [Vercel](https://vercel.com/) or another static hosting provider:

1. Import the GitHub repository into your hosting provider.
2. Use the repository root as the project directory.
3. No build command is required.
4. Deploy the static files.
5. Ensure the Supabase project is configured and the frontend uses the correct project URL and publishable/anon key.

## License

No license is currently specified in this repository. 
