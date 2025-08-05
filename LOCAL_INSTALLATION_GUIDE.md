# 🍽️ Odoo Cloud Kitchen - Local Installation Guide

This guide will help you set up the Odoo Cloud Kitchen project locally on your machine (Mac or Windows).

## 📋 Prerequisites

Before starting, ensure you have the following installed:

### **Required Software**
- **Python 3.11+** ([Download Python](https://www.python.org/downloads/))
- **Docker Desktop** ([Download Docker](https://www.docker.com/products/docker-desktop/))
- **Git** ([Download Git](https://git-scm.com/downloads))

### **Verify Installation**
```bash
# Check Python version
python3 --version

# Check Docker
docker --version

# Check Git
git --version
```

## 🚀 Quick Start

### **1. Clone the Repository**
```bash
# Clone the project
git clone https://github.com/moamenabdrabbu/odoo-centurion
cd centurion-odoo

# Or if you already have the project
cd /path/to/your/centurion-odoo
```

### **2. Set Up Virtual Environment**

#### **Mac/Linux:**
```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Verify activation (should show venv path)
which python
```

#### **Windows:**
```cmd
# Create virtual environment
python -m venv venv

# Activate virtual environment
venv\Scripts\activate

# Verify activation (should show venv path)
where python
```

### **3. Install Python Dependencies**

```bash
# Upgrade pip
pip install --upgrade pip

# Install psycopg2 binary (avoids compilation issues)
pip install psycopg2-binary==2.9.10

# Install other requirements (excluding psycopg2)
grep -v "psycopg2==" requirements.txt > requirements_modified.txt
pip install -r requirements_modified.txt
```

### **4. Set Up PostgreSQL Database with Docker**

```bash
# Start PostgreSQL container
docker run -d \
  --name odoo-postgres \
  -e POSTGRES_DB=odoo \
  -e POSTGRES_PASSWORD=odoo \
  -e POSTGRES_USER=odoo \
  -p 5432:5432 \
  postgres:15

# Verify container is running
docker ps

# Check container logs
docker logs odoo-postgres
```

### **5. Initialize Odoo Database**

```bash
# Initialize database with base modules
python3 odoo-bin -d odoo -i base --stop-after-init

# Verify database creation
docker exec -it odoo-postgres psql -U odoo -d odoo -c "\dt"
```

### **6. Start Odoo Development Server**

```bash
# Start Odoo in development mode
python3 odoo-bin -d odoo --dev=all

# Or run in background
python3 odoo-bin -d odoo --dev=all &
```

### **7. Access Odoo**

Open your browser and navigate to:
- **URL**: http://localhost:8069
- **Database**: `odoo`
- **Email**: `admin`
- **Password**: `admin`

## 🔧 Configuration for Cloud Kitchen

### **1. Install Required Apps**

After logging in to Odoo, install these apps in order:

1. **Point of Sale** (already installed)
2. **Website** (already installed)
3. **eCommerce** - For online ordering
4. **Inventory** (already installed)
5. **Purchase** (already installed)
6. **Accounting** (already installed)
7. **Delivery (Shipping)** - For delivery management
8. **Fleet** - For vehicle management
9. **CRM** - For customer management
10. **Project** - For workflow management
11. **Discuss** - For team communication
12. **Manufacturing** - For kitchen workflow management

### **2. Configure Kitchen Working Hours**

Since working hours aren't available in Companies, use Work Centers:

1. Go to **Manufacturing** → **Configuration** → **Work Centers**
2. Create new work center:
   - **Name**: "Main Kitchen"
   - **Code**: "KITCHEN-01"
3. Configure working hours for your kitchen schedule

### **3. Set Up Products and Menu**

1. **Create Product Categories**:
   - Simple Food Items
   - Bundles & Boxes
   - Raw Materials
   - Packaging

2. **Create Menu Products**:
   - Set product types as "Storable Product"
   - Configure prices and costs
   - Enable inventory tracking

### **4. Configure Payment Methods**

1. Go to **Website** → **Configuration** → **eCommerce** → **Payment Methods**
2. Create:
   - **Cash on Delivery**
   - **Credit/Debit Card** (configure payment gateway)

### **5. Set Up Delivery Methods**

1. Go to **Inventory** → **Configuration** → **Delivery Methods**
2. Create:
   - **In-House Delivery**
   - **Third-Party Delivery**

## 🛠️ Development Commands

### **Useful Commands**

```bash
# Start Odoo with specific database
python3 odoo-bin -d odoo --dev=all

# Start with custom port
python3 odoo-bin -d odoo --dev=all --http-port=8070

# Start with custom host
python3 odoo-bin -d odoo --dev=all --http-host=0.0.0.0

# Update modules
python3 odoo-bin -d odoo -u all

# Install specific module
python3 odoo-bin -d odoo -i module_name

# Database backup
python3 odoo-bin -d odoo --backup --backup-format=zip

# Restore database
python3 odoo-bin -d odoo --restore backup_file.zip
```

### **Docker Commands**

```bash
# Start PostgreSQL container
docker start odoo-postgres

# Stop PostgreSQL container
docker stop odoo-postgres

# View container logs
docker logs odoo-postgres

# Access PostgreSQL directly
docker exec -it odoo-postgres psql -U odoo -d odoo

# Backup database
docker exec odoo-postgres pg_dump -U odoo odoo > backup.sql

# Restore database
docker exec -i odoo-postgres psql -U odoo -d odoo < backup.sql
```

### **Virtual Environment Commands**

```bash
# Activate virtual environment (Mac/Linux)
source venv/bin/activate

# Activate virtual environment (Windows)
venv\Scripts\activate

# Deactivate virtual environment
deactivate

# Install new package
pip install package_name

# Update requirements.txt
pip freeze > requirements.txt
```

## 🔍 Troubleshooting

### **Common Issues**

#### **1. Port Already in Use**
```bash
# Find process using port 8069
lsof -i :8069  # Mac/Linux
netstat -ano | findstr :8069  # Windows

# Kill process
kill -9 <PID>
```

#### **2. Database Connection Issues**
```bash
# Check if PostgreSQL is running
docker ps | grep odoo-postgres

# Restart PostgreSQL container
docker restart odoo-postgres

# Check PostgreSQL logs
docker logs odoo-postgres
```

#### **3. Module Installation Issues**
```bash
# Update apps list
# Go to Apps → Update Apps List in Odoo interface

# Or via command line
python3 odoo-bin -d odoo --update=all
```

#### **4. Virtual Environment Issues**
```bash
# Recreate virtual environment
rm -rf venv  # Mac/Linux
rmdir /s venv  # Windows

# Create new virtual environment
python3 -m venv venv
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate  # Windows
```

### **Performance Optimization**

```bash
# Start Odoo with workers for better performance
python3 odoo-bin -d odoo --workers=2 --max-cron-threads=1

# Start with specific memory limits
python3 odoo-bin -d odoo --limit-memory-soft=2684354560 --limit-memory-hard=3221225472
```

## 📁 Project Structure

```
centurion-odoo/
├── addons/                 # Odoo modules
├── odoo/                   # Odoo core
├── venv/                   # Virtual environment
├── requirements.txt         # Python dependencies
├── requirements_modified.txt # Modified requirements
├── odoo-bin               # Odoo executable
├── LOCAL_INSTALLATION_GUIDE.md # This file
└── README.md              # Project documentation
```

## 🔐 Security Considerations

### **Production Settings**

For production deployment, consider:

1. **Change default passwords**
2. **Enable HTTPS**
3. **Configure firewall rules**
4. **Set up proper database backups**
5. **Use environment variables for sensitive data**

### **Development Security**

```bash
# Create .env file for sensitive data
touch .env

# Add to .env file
ODOO_DB_PASSWORD=your_secure_password
ODOO_MASTER_PASSWORD=your_master_password
```

## 📞 Support

### **Getting Help**

1. **Check Odoo logs**: Look for error messages in terminal output
2. **Docker logs**: `docker logs odoo-postgres`
3. **Odoo documentation**: [Odoo Documentation](https://www.odoo.com/documentation)
4. **Community forum**: [Odoo Community](https://www.odoo.com/forum)

### **Useful Resources**

- [Odoo Installation Guide](https://www.odoo.com/documentation/18.0/administration/install.html)
- [Docker PostgreSQL Documentation](https://hub.docker.com/_/postgres)
- [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)

## 🎯 Next Steps

After successful installation:

1. **Configure your cloud kitchen workflow**
2. **Set up your menu items**
3. **Configure payment methods**
4. **Set up delivery zones**
5. **Test the complete order flow**

---

**Happy Cooking! 🍳**

For issues or questions, please refer to the troubleshooting section or contact the development team. 