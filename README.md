# 🖼️ Product Showroom & Blogging Platform

A dynamic Django application designed for showcasing products or blog posts with integrated image handling and full CRUD (Create, Read, Update, Delete) functionality.

## 🚀 Features

- **📂 Product/Post Gallery**: Display items in an organized grid with high-quality images.
- **🔍 Detailed Views**: Dedicated pages for each item showing full descriptions and metadata.
- **🛠️ Management Dashboard**: Easy-to-use interface to add, edit, or remove content.
- **🖼️ Image Uploads**: Integrated image handling and storage.
- **📑 Excerpt Generation**: Automatic short description generation for quick browsing.

## 🛠️ Tech Stack

- **Backend**: Python, [Django](https://www.djangoproject.com/)
- **Frontend**: HTML5, CSS3, Bootstrap (or custom CSS)
- **Database**: SQLite3
- **Storage**: Django Media system for image uploads

## ⚙️ Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone <your-repo-url>
   cd "Blogging Platform Using Django"
   ```

2. **Create and activate a virtual environment**:
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   # If requirements.txt is missing, install basic Django
   pip install django pillow django-environ
   ```

4. **Environment Variables**:
   Create a `.env` file in the `blogsite` folder:
   ```env
   DEBUG=True
   SECRET_KEY=your_django_secret_key
   ```

5. **Run Migrations**:
   ```bash
   cd blogsite
   python manage.py migrate
   ```

6. **Start the server**:
   ```bash
   python manage.py runserver
   ```

## 📝 Usage

1. Access the `/admin` panel to create an initial user.
2. Navigate to the homepage to view the product gallery.
3. Click "Edit" or "Delete" (if authenticated) to manage content directly from the frontend.

## 📁 Project Structure

- `gallery/`: Core application module for products/posts.
- `media/`: Directory where uploaded images are stored.
- `blogsite/`: Project configuration and settings.

## 📄 License

Distributed under the MIT License.
