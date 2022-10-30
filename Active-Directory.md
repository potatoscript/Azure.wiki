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

    -  



[home](#home)


