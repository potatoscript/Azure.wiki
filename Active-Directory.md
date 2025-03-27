# 🔐 **Azure Active Directory (Azure AD)** 🛡️



## 🧠 **1. What is Azure Active Directory (Azure AD)?**

### 📚 **Definition:**
**Azure Active Directory (Azure AD)** is a **cloud-based identity and access management (IAM) service** provided by Microsoft. It helps organizations securely manage user identities, control access to applications, and protect sensitive information.  

---

### 🤔 **Imagine This:**
Your school has a **security guard** at the entrance who checks IDs before letting students in. 🏫  

- Only **authorized students** can enter.  
- Teachers can enter special rooms with extra privileges. 🧑‍🏫  
- Visitors need special permissions to enter.  

✅ **Azure AD works like that security guard!**  
It checks who you are and ensures that you can only access the applications you are allowed to use.  

---

### 💡 **In Simple Words:**
- **Azure AD = Security Guard for Your Apps** 🕵️‍♂️  
- It controls **who can log in and what they can do**.  

---

## ⚡ **2. How Does Azure AD Work?**

### 🕹️ **Azure AD at Work:**

1. **Sign-In Request:**  
   You try to log in to an application.  

2. **Authentication:**  
   Azure AD checks if your credentials (username and password) are correct.  

3. **Authorization:**  
   If you are authorized, Azure AD grants access to the requested application.  

4. **Access Granted:**  
   You can now use the application securely! 🎉  

---

### 🔄 **Single Sign-On (SSO) Magic:**
✅ Sign in once and access multiple applications without logging in again!  
✅ Azure AD uses **SSO** to make it easier for users to switch between apps.  

---

## 🏫 **3. Why Do We Need Azure AD?**

### 🎯 **1. Security First**
- Protects user identities from cyber threats.  
- Prevents unauthorized access with Multi-Factor Authentication (MFA).  

---

### 🎯 **2. Simplified Access**
- Enables Single Sign-On (SSO) for seamless app switching.  
- Reduces password fatigue by allowing one login for multiple apps.  

---

### 🎯 **3. User Management**
- Easily add, modify, or remove users.  
- Assign roles and permissions to different users.  

---

### 🎯 **4. Compliance and Auditing**
- Tracks user activities to ensure compliance with security policies.  
- Generates detailed audit logs for analysis.  

---

## 🛠️ **4. Core Features of Azure AD**

---

### 🔑 **1. Authentication and Authorization**
- Verifies user identity and grants or denies access.  
- Supports multiple authentication methods (passwords, certificates, etc.).  

---

### 🔄 **2. Single Sign-On (SSO)**
- Allows users to sign in once and access multiple apps without logging in again.  

---

### 🛡️ **3. Multi-Factor Authentication (MFA)**
- Adds an extra layer of security by requiring a second form of verification.  
✅ Password + Phone Code 📱  
✅ Password + Biometrics 🧑‍💻  

---

### 🧩 **4. Role-Based Access Control (RBAC)**
- Assigns specific roles to users, limiting what they can do.  
✅ Admins can modify settings.  
✅ Users can only access what they need.  

---

### 📚 **5. Conditional Access**
- Applies rules to allow or block access based on:  
✅ Location 🌏  
✅ Device Type 📱  
✅ Risk Level ⚠️  

---

### 📊 **6. Audit and Reporting**
- Tracks user activities and generates logs for security audits.  
- Identifies suspicious logins and prevents data breaches.  

---

## 📚 **5. Setting Up Azure Active Directory: Step-by-Step**

---

### 🛠️ **Step 1: Sign in to Azure Portal**
➡️ Go to [**Azure Portal**](https://portal.azure.com/)  
✅ Sign in using your Microsoft account.  

---

### 🧩 **Step 2: Create a New Directory**
1. Click on **Azure Active Directory** in the left menu.  
2. Select **Create a Directory**.  
3. Choose **Azure AD** and click **Create**.  

---

### 🎟️ **Step 3: Configure Basic Settings**
1. **Directory Name:** Give your directory a unique name.  
2. **Domain Name:** Choose a custom domain (e.g., `yourcompany.onmicrosoft.com`).  
3. Select the appropriate region and click **Create**.  

---

### 👥 **Step 4: Add Users to Azure AD**
1. Go to **Users** in the Azure AD menu.  
2. Click on **+ New User**.  
3. Fill in details like **username, name, and password**.  
4. Assign roles if needed and click **Create**. 🎉  

---

### 🔑 **Step 5: Enable Multi-Factor Authentication (MFA)**
1. Open **Azure AD** > **Security** > **Conditional Access**.  
2. Select **New Policy** and name it **MFA Policy**.  
3. Under **Assignments**, select **Users and Groups**.  
4. Choose **Require Multi-Factor Authentication** and click **Save**. ✅  

---

### 🔄 **Step 6: Enable Single Sign-On (SSO)**
1. Go to **Azure AD** > **Enterprise Applications**.  
2. Select an application to configure SSO.  
3. Enable **Single Sign-On** and save the settings.  

---

### 🎮 **Step 7: Test Your Setup**
1. Log in to your Azure Portal.  
2. Try accessing multiple applications to see SSO in action! 🎯  

---

## 🎮 **6. Fun Activities: Learn by Doing!**

---

### 🧩 **Activity 1: Draw Your Own Security Guard**
- Draw a **security guard** at the school gate.  
- Label it as **Azure AD** and explain how it protects your apps.  

---

### 🎮 **Activity 2: Create a New User in Azure AD**
- Create a **new user** in your Azure Portal.  
- Assign a role and practice logging in.  

---

### 🕵️‍♂️ **Activity 3: Enable MFA for Your User Account**
- Enable **MFA** for your account.  
- Test it by logging in with an additional security step!  




---

# home
AZ-104
* [What is AZ](#Active-Directory)

### Active-Directory
- Cloud based identity Provider
- Controls access to azure resources.
- Provides Authentication & Authorization services to Azure Portal, O365 & other SaaS
- Manage devices and ability to invite guest users from other AD (B2B) or Public IDP (B2C)
- Support OAuth, OpenID, SAML & WS-federation authentication protocols
  
![image](https://user-images.githubusercontent.com/55839355/198903735-c5e22a01-2b1e-427b-a790-785c1458b591.png)
- AD is Microsoft's cloud-based identity and access managements service, which helps your employees sign in and access resources
- Use Azure AD to implement Single-Sign On (SSO)
- AD comes in four editions
  1. Free MFA, SSO, Basic Security and Usage Reports, User Management
  2. Office 365 Apps Company Branding, SLA, Two-Sync between On-Premise and Cloud
  3. Premium 1 Hybrid Architecture, Advanced Group Access, Conditional Access
  4. Premium 2 Identity Protection, Identity Governance

- Azure AD can authorize and authenticate to multiple sources
  - To your on-premise AD
  - To your web-application
  - Allow users to login with their IpD eg. Facebook or Google
  - To Office 365 or Azure Microsoft

On-premises refers to IT infrastructure hardware and software applications that are hosted on-site.
 inside a building or on the area of land that it is on Full meals are available at restaurant on premises. No smoking on premises.

- Active Directory Terminology 
  - **Domain** is an area of a network organized by a single authentication database<br>
    An Active Directory domain is a logical grouping of AD objects on a network
  - **Domain Controller** is a server that authenticates user identities and authorizes their access to resources.
  - **Domain Computer** is a computer that is registered with a central authentication database A domain computer would be a AD Object
    - AN **AD Object** is the basic element of Active Directory such as Users, Groups, Printers, Computers, Shared folders
  - **Group Policy Object (GPO)** a virtual collection of policy settings. It controls what AD Objects have access to
  - **Organization Units (OU)** a subdivision within an Active Directory into which you can place users, groups, computer, and other organizational units.  
  - Directory Service a directory service, such as Active Directory Domain Services(AD DS), provides the methods for storing directory data and making this data available to network users ad administrators. A Directory service runs on Domain Controller

  - Azure AD Tenant is represents an organization in Azure Active Directory
  - A tenant is a dedicated Azure AD Service instance.
  - A tenant is automatically created when you sign up for either Microsoft Azure, Microsoft Intune, Microsoft 365
    Each Azure AD tenant is distinct and separate from other Azure AD tenants.
  
  - Azure Active Directory Domain Services (AD DS) 
    - in some cases you will need to setup your own domain controller(s) 
    - when doing a lift-and-shift from on-premise to Microsoft Azure and migrating Active Directory, Azure AD does not support some domain services.
    - Azure Active Directory Domain Services(AD DS) provides managed domain service such as: 
       - Domain joins
       - Group policies
       - Lightweight directory access protocol (LDAP)   
       - and Kerberos / NTLM authentication.
         You can use these domain services without the need to deploy, manage, and patch domain controllers(DCs) in the cloud.

    - Azure AD Connect is a hybrid service to connect your on-premise Active Directory to your Azure Account
    - Azure AD Connect allows for seamless Single Sign On from your on-premise workstation to Microsoft Azure
    - Azure AD Connect has the following features:
      - Password hash synchronization - sign-in method, synchronizes a hash of a users on-premises AD password with Azure AD
      - Pass-through authentication - sign-in method, allows users to use the same password on-premises and in the cloud
      - Federation integration - hybrid environment using an on-premises AD FS infrastructure, for certificate renewal
      - Synchronization - responsible for creating users, groups, and others objects, ensures on-premise and cloud data matches
      - Health Monitoring - robust monitoring and provide a central location in the Azure portal (Azure AD Connect Health) to view this activity
      
   - Active Directory - Users 
     - Users represent an identity for an person or employee in your domain.
     - A user has login credentials and can use them to log into the Azure Portal
     - You can assign roles and administrative roles to users 
     - you can add users to groups
     - you can enforce authentication methods such as (MFA) Multi-Factor Authentication
     - you can track users sign in
     - track devices user's login from and allow or deny devices.
     - assign Microsoft licenses 
         - Users - a user belongs  to your organization
         - Guest Users - a guest user belongs to another organization

  - Azure AD Groups
     - Groups lets the resource owner (or Azure AD directory owner), assign a set of access permissions to all the members of the group, instead of having to provide the rights one-by-one.
     - Groups contain:
         - Owners - Has permissions to add and remove members 
         - Members - Have permissions to do things
     - Assignment
         - You can assign roles directly to a group
         - You can assign applications directly to a group
     - Request to join Groups
         - The group owner can let users find their own groups to join, instead of assigning them.
         - The owner can also set up the group to automatically accept all users that join or to require approval.  

     - Assign Access Rights - There are four ways to assign resource access rights to your users:
         - Direct assignment - The resource owner directly assigns the user to the resource.
         - Group assignment - The resource owner assigns an Azure AD group to the resource, which automatically give3s all of the group members access to the resource
         - Rule-based assignment - the resource owner creates a group and users a rule to define which users are assigned to a specific resource.
         - External authority assignment - Access comes from an external source, such as an on-premises directory or a SaaS app. 
      







[home](#home)


