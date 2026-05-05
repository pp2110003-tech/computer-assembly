# 🖥️ Computer Assembly Hub - Complete Setup Guide

## Overview
A modern, fully-featured Computer Assembly website with:
- **Responsive Dashboard** with dark mode support
- **RESTful API** built with PHP
- **MySQL Database** with pre-populated data
- **Components Catalog** with filtering and sorting
- **PC Builds** (Budget, Mid-range, High-end)
- **Learning Center** with tutorials
- **PSU Calculator**
- **FAQ & Reviews System**

---

## 📋 Requirements

- **XAMPP** (PHP 7.4+, MySQL 5.7+, Apache)
- **Browser** with JavaScript enabled (Chrome, Firefox, Edge, Safari)
- **Text Editor** (VS Code recommended)

---

## 🚀 Installation & Setup

### Step 1: Setup Database

1. **Start XAMPP**
   - Open XAMPP Control Panel
   - Start Apache and MySQL services

2. **Create Database**
   - Open phpMyAdmin: `http://localhost/phpmyadmin`
   - Click "New" → Create database named `computer_assembly`
   - Go to "Import" tab
   - Upload `database/schema.sql`
   - Click "Import"

   ✅ Database is now ready with sample data!

### Step 2: Configure Project

1. **Place files in htdocs**
   ```bash
   C:\xampp\htdocs\computer-assembly\
   ```

2. **Update config file** (if needed)
   - Open `config/config.php`
   - Verify database credentials:
     ```php
     define('DB_HOST', 'localhost');    // Usually localhost
     define('DB_USER', 'root');         // Default XAMPP user
     define('DB_PASS', '');             // No password by default
     define('DB_NAME', 'computer_assembly');
     ```

### Step 3: Access Dashboard

Open your browser and navigate to:
```
http://localhost/computer-assembly/dashboard.html
```

---

## 📁 Project Structure

```
computer-assembly/
├── api/
│   ├── config.php              # Database config & CORS headers
│   ├── components.php          # Components CRUD endpoints
│   ├── builds.php              # Builds CRUD endpoints
│   └── resources.php           # Reviews, tutorials, FAQ endpoints
├── css/
│   └── modern-style.css        # Complete stylesheet with dark mode
├── database/
│   └── schema.sql              # Database schema & sample data
├── js/
│   ├── api-client.js           # API client class
│   └── app.js                  # Main application logic
├── dashboard.html              # Main dashboard
└── README.md                   # This file
```

---

## 🔌 API Endpoints

All endpoints support CORS headers - accessible from any origin!

### Components API
```
GET     /api/components.php              Get all components
GET     /api/components.php/{id}         Get specific component
POST    /api/components.php              Create component
PUT     /api/components.php/{id}         Update component
DELETE  /api/components.php/{id}         Delete component

Query Parameters:
- category: CPU, GPU, RAM, Storage, Motherboard, PSU, Cooling, Case
- sort: name, price, rating
- limit: Number of results (default: 50)
- offset: Pagination offset
```

### Builds API
```
GET     /api/builds.php                  Get all builds
GET     /api/builds.php/{id}             Get specific build
POST    /api/builds.php                  Create build
PUT     /api/builds.php/{id}             Update build
DELETE  /api/builds.php/{id}             Delete build

Query Parameters:
- type: Budget, Mid-Range, High-End, Gaming, Streaming, Workstation
- sort: total_price, name
- order: ASC, DESC
```

### Resources API
```
GET     /api/resources.php/reviews       Get all reviews
POST    /api/resources.php/reviews       Create review

GET     /api/resources.php/tutorials     Get all tutorials
GET     /api/resources.php/faq           Get all FAQ
GET     /api/resources.php/steps         Get assembly steps
```

### Example API Calls

**JavaScript:**
```javascript
// Get all CPUs
const res = await fetch('/api/components.php?category=CPU&sort=price&order=ASC');
const data = await res.json();
console.log(data);

// Or using the provided API client:
const components = await api.getComponents({ category: 'CPU' });
```

**cURL:**
```bash
# Get all GPU components
curl "http://localhost/computer-assembly/api/components.php?category=GPU"

# Create new component
curl -X POST "http://localhost/computer-assembly/api/components.php" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "NVIDIA RTX 4060",
    "category": "GPU",
    "brand": "NVIDIA",
    "model": "RTX 4060",
    "price": 299.99
  }'
```

---

## 🎨 Features

### Dashboard
- **Statistics Cards** - Total components, builds, average rating, reviews
- **Featured Components** - Display of popular items
- **Dark Mode Toggle** - User preference persistence
- **Real-time Data** - Auto-refresh capability

### Components Section
- **Advanced Search** - By name and brand
- **Filtering** - By category (CPU, GPU, RAM, etc.)
- **Sorting** - By name, price, or rating
- **Component Cards** - With specs, ratings, and pricing
- **Responsive Grid** - Auto-adjusts to screen size

### PC Builds Section
- **Pre-configured Builds** - Budget, Mid-range, High-end options
- **Build Details** - Components list, total cost, performance tier
- **Target Use** - Gaming, streaming, workstation, etc.

### Learning Center
- **Tutorials by Category** - CPU, GPU, Cooling, Assembly
- **Difficulty Levels** - Beginner, Intermediate, Advanced
- **Duration Info** - Estimated time for each tutorial
- **View Tracking** - Popular tutorials highlighted

### PSU Calculator
- **Component Wattage Input** - CPU, GPU, other components
- **Safety Margin** - Adjustable power headroom
- **Live Recommendations** - Bronze, Gold, Platinum options
- **Real-time Calculation** - Instant results

### FAQ Section
- **Expandable Q&A** - Click to reveal answers
- **Smooth Animations** - Professional transitions
- **Organized by Category** - Easy navigation

---

## 🌙 Dark Mode

Users can toggle dark mode using the button in the header. Preference is saved in browser's localStorage.

**To force dark mode on page load:**
```javascript
// In app.js, modify the initialization:
localStorage.setItem('darkMode', 'true');
```

---

## 🔐 Security Notes

The API includes:
- ✅ CORS headers (allows all origins for development)
- ✅ Input validation and escaping
- ✅ MySQL prepared-like statements via `real_escape_string()`
- ✅ Error handling with appropriate HTTP status codes

**For Production:**
- Add authentication (JWT tokens)
- Use prepared statements with mysqli
- Implement rate limiting
- Add request validation middleware
- Use HTTPS only
- Restrict CORS to specific origins

---

## 📊 Database Schema

### Components Table
- id, name, category, brand, model, description
- price, rating, reviews_count, specs (JSON)
- image_url, in_stock, created_at, updated_at

### Builds Table
- id, name, build_type, description, total_price
- cpu_id, gpu_id, ram_id, storage_id, motherboard_id, psu_id, cooling_id, case_id
- performance_tier, target_use, created_at, updated_at

### Reviews Table
- id, component_id, user_name, user_email
- rating, title, comment, verified_purchase
- helpful_count, created_at

### Tutorials Table
- id, title, category, description, content
- difficulty_level, duration_minutes, image_url, video_url
- resources (JSON), view_count, created_at, updated_at

### FAQ Table
- id, question, answer, category
- helpful_count, not_helpful_count, order_by, created_at, updated_at

### Assembly Steps Table
- id, step_number, title, description, detailed_guide
- tips, warnings, image_url, video_url
- difficulty_level, estimated_time, created_at

---

## 🎯 Usage Examples

### Adding New Component via API

```javascript
const newComponent = {
    name: "Intel Core i9-13900K",
    category: "CPU",
    brand: "Intel",
    model: "i9-13900K",
    description: "Top-tier desktop processor",
    price: 589.99,
    specs: {
        cores: 24,
        threads: 32,
        boost_clock: "5.8 GHz"
    },
    image_url: "https://example.com/i9.jpg"
};

await api.createComponent(newComponent);
```

### Filtering Components

```javascript
// Get all cooling solutions
const coolers = await api.getComponents({ category: 'Cooling' });

// Get CPUs sorted by price
const cpus = await api.getComponents({ 
    category: 'CPU', 
    sort: 'price', 
    order: 'ASC' 
});
```

### Creating a Review

```javascript
const review = {
    component_id: 1,
    user_name: "John Doe",
    user_email: "john@example.com",
    rating: 5,
    title: "Excellent CPU!",
    comment: "Works perfectly with my build",
    verified_purchase: true
};

await api.createReview(review);
```

---

## 🐛 Troubleshooting

### "Cannot GET /api/components.php"
- **Issue**: API file not found or incorrect path
- **Solution**: Check that all files are in correct folder: `htdocs/computer-assembly/api/`

### "CORS Error"
- **Issue**: Browser blocking cross-origin request
- **Solution**: Ensure `config.php` has CORS headers - they should be already set

### "Connection Failed"
- **Issue**: Cannot connect to database
- **Solution**:
  1. Start MySQL service in XAMPP
  2. Verify credentials in `config/config.php`
  3. Check database exists in phpMyAdmin

### "No data displays"
- **Issue**: API returns data but nothing shows on page
- **Solution**:
  1. Open browser console (F12)
  2. Check for JavaScript errors
  3. Verify API response in Network tab

---

## 📱 Responsive Design

The dashboard is fully responsive:
- **Desktop** (1920px+): Full sidebar + content
- **Tablet** (768px+): Collapsible sidebar
- **Mobile** (<768px): Full-width content with mobile menu

---

## 🚀 Performance Tips

1. **Lazy Loading** - Images load on demand
2. **Caching** - Browser caches API responses
3. **Pagination** - Load limited results initially
4. **Minification** - Compress CSS/JS in production
5. **CDN** - Use for Font Awesome and large assets

---

## 📝 License

This project is created for educational purposes.

---

## ✨ Future Enhancements

- [ ] User authentication and profiles
- [ ] Shopping cart functionality
- [ ] Advanced search with filters
- [ ] Admin panel for content management
- [ ] Email notifications
- [ ] Video tutorials integration
- [ ] Community forum
- [ ] Build comparison tool
- [ ] Price tracking
- [ ] Mobile app

---

## 📧 Support

For issues or questions, refer to the inline documentation in code files or check browser console for error messages.

**Happy PC Building! 🖥️**
