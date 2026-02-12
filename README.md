# DEDUCT: A Secure Deduplication of Textual Data in Cloud Environments

## Overview

DEDUCT is an innovative data deduplication system designed for secure textual data management in cloud environments. This project implements a hybrid approach combining cloud-side and client-side deduplication mechanisms to achieve high compression rates while maintaining robust data security.

**Research Publication:** IEEE Transaction Access on Cloud Computing, Volume: 12, Issue Date: 24.May.2024

## Key Features

- **Hybrid Deduplication Approach**: Combines cloud-side and client-side deduplication mechanisms
- **High Compression Rate**: Achieves compression rates of nearly 66%
- **Security-First Design**: Resistant to side-channel attacks
- **Lightweight Processing**: Suitable for resource-constrained devices like IoT devices
- **Multi-Role Architecture**: Supports Data Owners, End Users, Cloud Server, and Key Distribution Center
- **Encrypted Storage**: All data is encrypted before storage in the cloud
- **Audit Trail**: Comprehensive logging and audit capabilities
- **File Ranking System**: Tracks file popularity and usage

## System Architecture

The system consists of four main components:

### 1. Data Owner (DO)
- Upload encrypted files to the cloud
- Update existing files
- Delete files
- View uploaded files
- Audit file operations
- Manage file deduplication

### 2. End User Client (EU)
- Search for files in the cloud
- View available files
- Download encrypted files
- Request secret keys for file access
- Request decryption keys from Key Distribution Center

### 3. Cloud Server (C)
- Authorize Data Owners and End Users
- Manage file transactions
- Store encrypted files with deduplication
- Track encryption key details
- Monitor and detect attackers
- Generate file ranking based on access patterns
- Provide performance metrics (Time Delay, Throughput)

### 4. Key Distribution Center (AS)
- Distribute secret keys to authorized users
- Handle decryption key requests
- Manage cryptographic key lifecycle

## Technology Stack

### Backend
- **Language**: Java (JSP - JavaServer Pages)
- **Web Server**: Apache Tomcat (implied by JSP usage)
- **Database**: MySQL 5.x
- **JDBC Driver**: MySQL Connector/J 5.1.5

### Security & Cryptography
- **Bouncy Castle**: JCE provider for cryptographic operations (bouncycastle-jce-jdk13-112.jar)
- **Encryption**: AES and other symmetric/asymmetric algorithms
- **Key Management**: Secure key distribution and storage

### Additional Libraries
- **File Upload**: MultipartRequest (multipartrequest.jar, cos.jar)
- **Email**: JavaMail API (mail.jar, activation.jar)
- **JSON Processing**: json_simple-1.1.jar
- **Pagination**: pager-taglib.jar
- **Servlet API**: servlet-api.jar

### Frontend
- **HTML/XHTML**: Standard web pages
- **CSS**: Custom styling (style.css)
- **JavaScript**: 
  - Cufon for font rendering
  - Custom scripts for file handling

## Database Schema

The system uses a MySQL database named `deduct` with the following main tables:

- **downer**: Data owner registration and profile information
- **euser**: End user registration and profile information
- **cloudserver**: Stores encrypted file metadata and content
- **as1**: Key Distribution Center credentials
- **cloud**: Cloud server credentials
- **attacker**: Logs unauthorized access attempts
- **audit_log**: Tracks file audit operations
- **deduplication_log**: Records deduplication operations
- **encryption_key**: Manages encryption keys
- **file_transactions**: Tracks all file operations
- **secret_key**: Stores secret keys for authorized users

## Installation & Setup

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- Apache Tomcat 7.x or higher
- MySQL Server 5.x or higher
- Web browser (Chrome, Firefox, Edge, etc.)

### Installation Steps

1. **Database Setup**
   ```bash
   # Login to MySQL
   mysql -u root -p
   
   # Execute the database script
   source Database/Database.sql
   ```

2. **Configure Database Connection**
   - Edit `connect.jsp` to update database credentials:
   ```jsp
   connection = DriverManager.getConnection(
       "jdbc:mysql://localhost:3306/deduct",
       "root",
       "root"
   );
   ```

3. **Deploy Application**
   - Copy the entire project folder to Tomcat's `webapps` directory
   - Rename the folder to a simpler name (e.g., `deduct`) if desired
   - Ensure all JAR files are in the `WEB-INF/lib` directory

4. **Start Tomcat Server**
   ```bash
   # Windows
   catalina.bat start
   
   # Linux/Mac
   ./catalina.sh start
   ```

5. **Access Application**
   - Open browser and navigate to: `http://localhost:8080/deduct/index.html`

## Default Credentials

The system comes with pre-configured accounts for testing:

- **Cloud Server**: Check `cloud` table in database
- **Key Distribution Center**: Check `as1` table in database
- **Data Owners**: Register through the registration page
- **End Users**: Register through the registration page

## Usage Guide

### For Data Owners

1. **Register/Login**: Access the Data Owner portal
2. **Upload Files**: 
   - Select file to upload
   - System automatically encrypts and checks for duplicates
   - Generates trapdoor for secure searching
3. **Manage Files**: Update, delete, or audit your files
4. **View Statistics**: Monitor file access and deduplication status

### For End Users

1. **Register/Login**: Access the End User Client portal
2. **Search Files**: Use keyword-based search with trapdoor mechanism
3. **Request Access**: 
   - Request secret key from Data Owner
   - Request decryption key from Key Distribution Center
4. **Download Files**: Download and decrypt authorized files

### For Cloud Administrator

1. **Login**: Access Cloud portal
2. **Authorize Users**: Approve Data Owner and End User registrations
3. **Monitor System**: 
   - View file transactions
   - Track attackers
   - Analyze file rankings
   - Monitor performance metrics

## Security Features

### Encryption
- Files are encrypted before upload using AES encryption
- Encryption keys are securely distributed through Key Distribution Center
- Trapdoor mechanism for secure searching without revealing content

### Deduplication Security
- Client-side preprocessing prevents information leakage
- Cloud-side verification ensures data integrity
- Duplicate detection without exposing plaintext

### Attack Prevention
- Side-channel attack resistance
- Attacker detection and logging
- Content-based attack monitoring
- Unauthorized access prevention

## Performance Metrics

The system provides comprehensive performance analysis:

- **Time Delay**: Measures upload/download latency
- **Throughput**: Tracks data transfer rates
- **Compression Rate**: Monitors deduplication efficiency (~66%)
- **Storage Savings**: Calculates space saved through deduplication

## Project Structure

```
DEDUCT/
├── index.html                 # Landing page
├── connect.jsp               # Database connection configuration
├── style.css                 # Main stylesheet
├── Work.txt                  # Project information
│
├── Database/
│   └── Database.sql          # Database schema and initial data
│
├── WEB-INF/
│   ├── web.xml              # Web application configuration
│   ├── lib/                 # JAR dependencies
│   └── classes/             # Compiled Java classes
│
├── images/                   # Image resources
├── js/                      # JavaScript files
├── Gallery/                 # File gallery storage
├── sources/                 # Source files
│
├── Data Owner Pages (DO_*.jsp)
│   ├── DO_Login.jsp         # Data Owner login
│   ├── DO_Main.jsp          # Data Owner dashboard
│   ├── DO_Register.jsp      # Data Owner registration
│   ├── DO_Upload*.jsp       # File upload functionality
│   ├── DO_Update*.jsp       # File update functionality
│   ├── DO_Delete*.jsp       # File deletion functionality
│   ├── DO_ViewFiles.jsp     # View uploaded files
│   └── DO_AuditData.jsp     # Audit operations
│
├── End User Pages (EU_*.jsp)
│   ├── EU_Login.jsp         # End User login
│   ├── EU_Main.jsp          # End User dashboard
│   ├── EU_Register.jsp      # End User registration
│   ├── EU_Search*.jsp       # File search functionality
│   ├── EU_Download*.jsp     # File download functionality
│   ├── EU_SecretKey.jsp     # Secret key request
│   └── EU_DecryptKey.jsp    # Decryption key request
│
├── Cloud Pages (C_*.jsp)
│   ├── C_Login.jsp          # Cloud login
│   ├── C_Main.jsp           # Cloud dashboard
│   ├── C_AuthoUser.jsp      # Authorize end users
│   ├── C_AuthoOwner.jsp     # Authorize data owners
│   ├── C_ViewFiles.jsp      # View all files
│   ├── C_Transactions.jsp   # View transactions
│   ├── C_Attackers.jsp      # View attackers
│   └── C_FileRank.jsp       # File ranking
│
└── Key Distribution Center Pages (AS_*.jsp)
    ├── AS_Login.jsp         # KDC login
    ├── AS_Main.jsp          # KDC dashboard
    ├── AS_SecPer.jsp        # Secret key distribution
    └── AS_DecReq.jsp        # Decryption key requests
```

## Research Background

DEDUCT addresses the exponential growth of textual data in Vision-and-Language Navigation tasks, which poses significant challenges for data management in large-scale storage systems. The system was evaluated on the Touchdown dataset, consisting of human-written navigation instructions for routes.

### Key Research Contributions

1. **Hybrid Deduplication**: Novel combination of client-side and cloud-side mechanisms
2. **Security Preservation**: Maintains confidentiality during deduplication
3. **Lightweight Design**: Suitable for IoT and resource-constrained devices
4. **Attack Resistance**: Designed to resist side-channel attacks
5. **High Efficiency**: 66% compression rate with minimal overhead

## Key Concepts

- **Cloud Service Provider**: Centralized storage and management
- **Compression**: Efficient data reduction techniques
- **Secure Data Deduplication**: Privacy-preserving duplicate elimination
- **Textual Data Deduplication**: Specialized for text-based content
- **Trapdoor Mechanism**: Secure searchable encryption
- **Key Distribution**: Secure key management and distribution

## Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Verify MySQL is running
   - Check credentials in `connect.jsp`
   - Ensure database `deduct` exists

2. **File Upload Issues**
   - Check `Gallery` folder permissions
   - Verify file size limits in Tomcat configuration
   - Ensure multipart libraries are present

3. **Encryption Errors**
   - Verify Bouncy Castle JAR is in WEB-INF/lib
   - Check Java security policy settings

4. **Page Not Found**
   - Verify Tomcat is running
   - Check application context path
   - Ensure all JSP files are present

## Future Enhancements

- REST API for mobile applications
- Enhanced analytics dashboard
- Multi-cloud support
- Advanced machine learning for duplicate detection
- Real-time collaboration features
- Enhanced audit trail with blockchain integration

## License

This project is developed for research and educational purposes based on the IEEE publication.

## Contact & Support

For questions, issues, or contributions related to this research implementation, please refer to the original IEEE publication:

**DEDUCT: A Secure Deduplication of Textual Data in Cloud Environments**  
IEEE Transaction Access on Cloud Computing, Volume: 12, Issue Date: 24.May.2024

## Acknowledgments

This implementation is based on research in secure data deduplication for cloud environments, focusing on textual data management and privacy preservation.

---

**Note**: This is a research prototype. For production deployment, additional security hardening, performance optimization, and compliance measures should be implemented.
# DEDUCT
