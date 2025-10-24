# 📥 Installation Guide

Complete guide to installing and setting up HealthFirst Hospital Management System.

## 📋 Prerequisites

### Required Software

| Software | Version | Download Link |
|----------|---------|---------------|
| ☕ Java JDK | 11+ | [Oracle JDK](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) |
| 🗄️ MySQL | 8.0+ | [MySQL Downloads](https://dev.mysql.com/downloads/) |
| 📦 Maven | 3.6+ | [Maven Downloads](https://maven.apache.org/download.cgi) |
| 💻 IDE | Latest | [IntelliJ IDEA](https://www.jetbrains.com/idea/) |
| 🔧 Git | Latest | [Git Downloads](https://git-scm.com/downloads) |

### System Requirements

- **RAM:** Minimum 4GB (8GB recommended)
- **Storage:** At least 2GB free space
- **OS:** Windows 10+, macOS 10.14+, or Linux

## 🚀 Installation Steps

### Step 1: Verify Prerequisites

```bash
# Check Java version
java -version
# Should show: java version "11.x.x" or higher

# Check Maven version
mvn -version
# Should show: Apache Maven 3.6.x or higher

# Check MySQL
mysql --version
# Should show: mysql Ver 8.0.x
```

### Step 2: Clone Repository

```bash
# Clone the repository
git clone https://github.com/IT24102083/hospital-management-system.git

# Navigate to project directory
cd hospital-management-system

# Verify files
ls -la
```

### Step 3: Database Setup

#### Option A: Using MySQL Command Line

```bash
# Login to MySQL
mysql -u root -p

# Create database
CREATE DATABASE IF NOT EXISTS hospital_management;

# Verify database creation
SHOW DATABASES;

# Exit MySQL
exit;
```

#### Option B: Using MySQL Workbench

1. Open MySQL Workbench
2. Connect to your local MySQL server
3. Create new schema: `hospital_management`
4. Execute the `data.sql` file from `src/main/resources/`

#### Import Sample Data

```bash
# Import sample data
mysql -u root -p hospital_management < src/main/resources/data.sql

# Verify data import
mysql -u root -p -e "USE hospital_management; SHOW TABLES;"
```

### Step 4: Configure Application

1. **Open configuration file:**
   ```bash
   nano src/main/resources/application.properties
   ```

2. **Update database credentials:**
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/hospital_management?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
   spring.datasource.username=root
   spring.datasource.password=YOUR_MYSQL_PASSWORD
   ```

3. **Configure email settings:**
   ```properties
   spring.mail.username=your-email@gmail.com
   spring.mail.password=your-app-password
   ```

   > 💡 **Tip:** Generate Gmail App Password at [Google Account Security](https://myaccount.google.com/security)

4. **Set upload directory:**
   ```properties
   app.upload.dir=uploads/medicines
   ```

### Step 5: Build Project

```bash
# Clean and build
mvn clean install

# Skip tests for faster build (optional)
mvn clean install -DskipTests
```

**Expected Output:**
```
[INFO] BUILD SUCCESS
[INFO] Total time: 45.234 s
```

### Step 6: Run Application

#### Option A: Using Maven

```bash
mvn spring-boot:run
```

#### Option B: Using JAR File

```bash
java -jar target/hospital-management-system-0.0.1-SNAPSHOT.jar
```

#### Option C: From IDE (IntelliJ IDEA)

1. Open project in IntelliJ IDEA
2. Wait for Maven dependencies to download
3. Locate `HospitalManagementSystemApplication.java`
4. Right-click → **Run 'HospitalManagementSystemApplication'**

### Step 7: Verify Installation

1. **Check console output:**
   ```
   Started HospitalManagementSystemApplication in X.XXX seconds
   ```

2. **Access application:**
   - Open browser: http://localhost:8080
   - You should see the landing page

3. **Test login:**
   - Username: `admin`
   - Password: `password`

## 🔍 Post-Installation Checks

### Verify Database Connection

```sql
-- Login to MySQL
mysql -u root -p hospital_management

-- Check tables
SHOW TABLES;

-- Verify user data
SELECT * FROM users LIMIT 5;
```

### Test Email Configuration

```bash
# Check logs for email service initialization
tail -f logs/application.log | grep "mail"
```

### Verify File Upload Directory

```bash
# Check if directory exists
ls -la uploads/medicines/

# Create if not exists
mkdir -p uploads/medicines
chmod 755 uploads/medicines
```

## 🐛 Common Installation Issues

### Issue 1: Port 8080 Already in Use

```bash
# Find process using port 8080
lsof -i :8080

# Kill the process (replace PID)
kill -9 <PID>

# Or change port in application.properties
server.port=8081
```

### Issue 2: MySQL Connection Failed

```properties
# Try adding these parameters
spring.datasource.url=jdbc:mysql://localhost:3306/hospital_management?allowPublicKeyRetrieval=true&useSSL=false
```

### Issue 3: Maven Build Failed

```bash
# Clear Maven cache
rm -rf ~/.m2/repository

# Rebuild
mvn clean install -U
```

### Issue 4: Permission Denied on Upload Directory

```bash
# Fix permissions
sudo chmod -R 755 uploads/
sudo chown -R $USER:$USER uploads/
```

## 🔄 Updating the Application

```bash
# Pull latest changes
git pull origin main

# Rebuild
mvn clean install

# Restart application
```

## 🧹 Uninstallation

```bash
# Stop the application (Ctrl+C)

# Drop database
mysql -u root -p -e "DROP DATABASE hospital_management;"

# Remove project directory
cd ..
rm -rf hospital-management-system
```

## 📚 Next Steps

- [⚙️ Configuration Guide](Configuration-Guide) - Detailed configuration options
- [🔧 Initial Setup](Initial-Setup) - First-time setup wizard
- [👨‍⚕️ Admin Guide](Admin-Guide) - Learn to manage the system

## 💡 Tips

- Always use environment variables for sensitive data
- Keep your MySQL password secure
- Regularly backup your database
- Monitor application logs for errors

---

**Need Help?** [Troubleshooting Guide](Troubleshooting) | [FAQ](FAQ)